# AgenticAdvertising.Org - Advertising Context Protocol (AdCP)

*The following text will be proposed as a change request to the*
[Advertising Context Protocol specification](https://docs.adcontextprotocol.org/docs/intro)
*and its published JSON Schemas, version 3.3.4, and applies equally to the
IAB Tech Lab Agentic Advertising Management Protocols (AAMP) where they
exchange the same classes of data.*

## Why AdCP needs labels

AdCP tasks move exactly the data whose terms matter most. The
`sync_audiences` task carries hashed email addresses, hashed phone numbers
and universal identifiers for individual people. The `get_signals` task
returns audience segments a provider offers for activation. The `log_event`
task carries the identifiers used to attribute a conversion to ad delivery.
The Trusted Match Protocol's `identity_match` request carries identity
tokens at the moment an impression is served. The `acquire_rights` task
grants the right to use a person's likeness, voice or name, including in
generated content.

Today the terms under which any of that data may be used travel outside the
protocol, in contracts the receiving agent cannot see, so an autonomous
agent cannot know whether it is permitted to hold, use or forward what it
has just received. AdCP's existing fields either name a category, such as
the lawful basis in `consent_basis`, or carry commercial parameters, such as
the price and dates in the `terms` of a rights grant. None of them points to
the document that holds the terms. Agents transact in milliseconds and
cannot ask a lawyer, which makes unambiguous machine-readable terms a
precondition for agentic advertising rather than an optimization of it.

AdCP specifies
[RFC 9421 HTTP Message Signatures](https://docs.adcontextprotocol.org/docs/trust)
for requests on mutating calls and for webhook deliveries, and makes signing
normative on mutating calls from version 3.1. A label carried inside a
signed request arrives with proof of who attached the label and that the
label was not altered in transit. The signature answers who sent the
request, and the label answers on what terms.

## Labeling

AdCP planning-time requests and responses are JSON documents defined by
published JSON Schemas and carried over MCP or A2A. Serve-time requests in
the Trusted Match Protocol use the Trusted Match HTTP profile, covered in
[Serve-time requests](#serve-time-requests). As with the
[OpenRTB deployment](OpenRTB.md), labeling applies to this hierarchy.

Any object in an AdCP task request or response, including the root, can
have a member called `tdl` which provides an array of URIs that are labels
for the terms relied upon by the creator of the document to collect, share,
and use the associated data at that object and all descendant objects.

Each entry in the `tdl` array MUST point to a human readable document that
describes the terms associated with the data at the object.

TDL documents must be immutable and never change once published. They
should therefore contain a version component in their construction.

If the implementor detects a change to the content of the TDL document
which does not relate to user preferences such as language, then the
implementor SHOULD consider the TDL value to be unusable and reject it. This
behavior encourages authors of TDL documents to exercise strict version
controls.

The root level of a task request or response SHOULD contain a `tdl` field.
Where it does not then the recipient cannot assume anything and MUST
operate as if no terms are known. That might mean in practice they reject
the entire message. That will be a choice for each individual recipient and
will likely change as agent implementations mature.

Until AdCP adopts the `tdl` member, a party MAY carry the same array as
`ext.tdl` on any object that has an `ext` object, which AdCP describes as
the place for "features being proposed for standardization". A recipient
that reads `tdl` SHOULD also read `ext.tdl`.

Most planning-time objects in version 3.3.4 already accept members their
schemas do not list. The `sync_audiences`, `get_signals` and rights examples
below are valid against the version 3.3.4 schemas as they stand, `tdl`
members included.

### Evaluation

The `tdl` array entries MUST apply to all descendant objects.

Where a descendant object contains a `tdl` field the ancestor `tdl` entry is
**replaced**. This is needed to enable a general TDL entry and the
subsequent signaling of exclusions subject to different TDLs.

For example, a `sync_audiences` request whose root `tdl` covers the whole
upload, while each audience member, which holds hashed identifiers for a
person, carries its own stricter terms. The `consent_basis` field names a
category, and the TDLs point to the documents that hold the terms.

```json
{
    "$schema": "https://adcontextprotocol.org/schemas/3.3.4/media-buy/sync-audiences-request.json",
    "tdl": [ "https://ex.io/agentic-media-buy-v1.html" ],
    "idempotency_key": "4f1c2b9e-7d3a-4c1e-9b2f-6a8d0e5c7b13",
    "account": { "account_id": "acct-1042" },
    "audiences": [
        {
            "audience_id": "crm-loyalty-2026-12",
            "audience_type": "crm",
            "consent_basis": "consent",
            "add": [
                {
                    "external_id": "crm-000731",
                    "hashed_email": "b4c9a289323b21a01c3e940f150eb9b8c542587f1abfd8f0e1cc1ffc5e475514",
                    "uids": [ { "type": "id5", "value": "ID5*Zpg1..." } ],
                    "tdl": [ "https://ex.io/eu-crm-ids-v2.html" ]
                }
            ]
        }
    ]
}
```

For example, a `get_signals` response where each signal a data provider
offers carries the terms under which activation is permitted, so a buyer
agent can reject a signal whose terms the buyer cannot meet before any spend
is committed.

```json
{
    "$schema": "https://adcontextprotocol.org/schemas/3.3.4/signals/get-signals-response.json",
    "status": "completed",
    "cache_scope": "public",
    "tdl": [ "https://ex.io/signals-catalog-v1.html" ],
    "signals": [
        {
            "signal_ref": {
                "scope": "data_provider",
                "data_provider_domain": "data.example",
                "signal_id": "auto-intenders-uk"
            },
            "signal_agent_segment_id": "seg-auto-intenders-uk",
            "name": "UK auto intenders",
            "description": "Browsers researching a car purchase in the last 30 days",
            "signal_type": "marketplace",
            "deployments": [
                { "type": "platform", "platform": "dsp.example", "is_live": false }
            ],
            "tdl": [ "https://ex.io/eu-segments-consented-v3.html" ]
        }
    ]
}
```

For example, the `terms` object of an `acquire_rights` response, where the
TDL points to the license that governs the grant, alongside the price, uses
and dates that AdCP already carries.

```json
{
    "$schema": "https://adcontextprotocol.org/schemas/3.3.4/brand/rights-terms.json",
    "pricing_option_id": "po-likeness-q1",
    "amount": 25000,
    "currency": "USD",
    "period": "one_time",
    "uses": [ "likeness", "ai_generated_image" ],
    "start_date": "2027-01-01",
    "end_date": "2027-03-31",
    "tdl": [ "https://ex.io/likeness-license-v1.html" ]
}
```

### Filtering

Recipients will create masks of the document's tree structure containing
only `tdl` array entries that list the entries that they wish to include or
reject for specific purposes.

An agent is the ideal enforcement point for such masks, because the
protocol requires the agent to construct and validate every message against
a published schema anyway. A buyer agent would strip audience members whose
TDL the buyer has not accepted before activation, and a sales agent would
decline `create_media_buy` requests whose targeting rests on data carrying
terms the publisher does not permit. The Governance protocol's
`check_governance` task is a natural place to report TDL acceptance and
rejection decisions.

## Serve-time requests

The Trusted Match Protocol's `identity_match` and `context_match` requests
are closed. Both schemas set `additionalProperties` to false and leave out
`ext` and `context`, so that extension data cannot carry or correlate
identity across the privacy boundary between the two requests. A `tdl`
member cannot be added to either request without a change to its schema.

The change requested is a `tdl` member on each entry of `identities` in
`identity_match`. AdCP has already widened the same schema at the same
point for `attestation`, which the schema describes as verifiable proof
"ABOUT this identity", on the identity side of the boundary. A TDL belongs
on the same side, because the TDL describes the terms of one identity token
and carries no page context. `context_match` carries no identity and needs
no change.

```json
{
    "$schema": "https://adcontextprotocol.org/schemas/3.3.4/trusted-match/identity-match-request.json",
    "type": "identity_match_request",
    "request_id": "im-7f3a9c",
    "seller_agent_url": "https://seller.example/adcp",
    "identities": [
        {
            "uid_type": "id5",
            "user_token": "ID5*Zpg1...",
            "tdl": [ "https://ex.io/eu-ids-v2.html" ]
        }
    ]
}
```

The example is valid against the version 3.3.4 schema except for the `tdl`
member, which the closed schema rejects until the change is made.

## AAMP

The IAB Tech Lab
[Agentic Audiences](https://github.com/IABTechLab/agentic-audiences)
specification, version 1.0, part of AAMP, already contemplates permitted
uses and a time-to-live for consented data, in `consent.permissible_uses`
and `consent.ttl_seconds`. The specification also points at terms by
address, in `licensing.usage_terms_url`, a single URI for the terms of the
embedding model. A `tdl` array is the general form of that field and would
apply to the same objects for the same reasons. The objects in the Agentic
Audiences schema are closed, so a `tdl` member needs a schema change there
as well.

## Schema change

The change to the published JSON Schemas is one shared definition,

```json
"tdl": {
    "type": "array",
    "items": { "type": "string", "format": "uri" },
    "description": "Terms Document Locators for the terms under which the data at this object and its descendants is provided."
}
```

referenced from every object definition, the closed `identities` entries of
`identity_match` included, so no task is excluded and future protocols
inherit labeling without further changes.
