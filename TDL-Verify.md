# TDL Verify

*This document describes one way for a party to publish which other parties
it has an agreement with that incorporates a terms document, so that anyone
can check both sides of the agreement. The approach supports the
[proposal](Proposal.md) but the proposal does not require the approach.
Other approaches can be used alongside this one or instead of it, and nothing
here changes how data is labelled with a Terms Document Locator (TDL).*

## Why publish lists

A TDL attached to data identifies the terms under which the data is
provided. A TDL cannot show which parties have agreed to those terms, and
several parties need to know. A sender may only be allowed to pass labelled
data to parties that are bound by the terms. A recipient may need to show
that it was entitled to the data it received. Anyone reviewing a supply
chain wants to know which parties in the chain have agreed to the terms.

With this approach each party publishes, on its own domain, one list for
each TDL it has incorporated into agreements. The list names the domains of
the other parties to those agreements. When the lists two parties publish
for a TDL name each other, both parties have stated that they have an
agreement that incorporates the terms document.

Because each party publishes its own lists, anyone can start from one party
and one TDL and follow the lists from party to party to find every party
that states it has the TDL in an agreement. The supply chain that
incorporates a TDL becomes transparent and easy to inspect, and nobody has
to keep a central list or decide who appears on one.

The proposal's [TDL guidance](Proposal.md#tdl-guidance) says parties MAY
publish "the TDLs that they share or use data under such that they are
easily inspectable by other market participants". This document describes
one way to do that.

## Publishing a list

### Where a list is published

A party publishes one list for each TDL. The list is found at a well-known
URI on the party's domain, made by putting the TDL, with its leading
`https://` removed, after `/.well-known/tdl-verify/`.

| TDL | Party | The party's list |
| --- | --- | --- |
| `https://ex.io/eu-ads-v1.txt` | `publisher.example` | `https://publisher.example/.well-known/tdl-verify/ex.io/eu-ads-v1.txt` |
| `https://ex.io/eu-ads-v1.txt` | `ssp.example` | `https://ssp.example/.well-known/tdl-verify/ex.io/eu-ads-v1.txt` |

Publishers and readers both write the host of the TDL in lower case and copy
the rest of the TDL exactly as it appears.

Only a TDL that is an `https` URL with no query and no fragment has a list
under this approach. Other TDLs, including those that are not URLs, are not
covered.

Lists MUST be served over HTTPS.

### What a list contains

A list is plain text in UTF-8 with one domain on each line. Blank lines are
ignored, and so is anything from a `#` to the end of its line. A line that
is not a domain name is ignored, so an error page served in place of a list
names no party.

```text
# Parties publisher.example has an agreement with that incorporates
# https://ex.io/eu-ads-v1.txt
ssp.example
exchange.example
```

Publishers SHOULD serve a list with the media type
`text/plain; charset=utf-8`. Readers MUST treat the body of a list as plain
text whatever the file extension in its address or the `Content-Type` of the
response. The address of a list ends however the TDL ends, and many web
servers choose a `Content-Type` from the file extension, so a list for a TDL
ending in `.html` may be served as `text/html`.

A party that wants its lists to be read from web pages SHOULD serve the
lists with an `Access-Control-Allow-Origin` header that allows a page to
read them.

## What a list means

A line naming `ssp.example` in the list that `publisher.example` publishes
for a TDL is a statement by `publisher.example` that `publisher.example` has
an agreement with the party at `ssp.example`, and that the agreement
incorporates the terms document the TDL identifies.

Two parties are shown to have a terms document in an agreement with each
other only when each party's list for the TDL names the other party. A line
in one party's list on its own shows nothing about the other party.

Each list is a statement by the party that publishes the list. The name
`tdl-verify` describes what a reader does with lists, which is to compare
the lists of two parties.

A party is known by the domain it publishes its lists on. Domains are
compared exactly, ignoring case, so a line naming `ssp.example` does not
cover `eu.ssp.example`.

## Reading lists

Any party can read a list. Examples include a sender checking a recipient
before passing labelled data on, a recipient showing that it was entitled to
data it received, an intermediary checking on behalf of the parties it
serves, and an auditor reviewing a supply chain.

- A reader MUST ignore a list that is not served over HTTPS.
- A reader MUST NOT follow a redirect to a different host.
- A reader MUST treat a list that cannot be fetched as naming no party.
- A reader SHOULD NOT keep a list for longer than the HTTP caching headers
  of the response allow. Where the response carries no caching headers, a
  reader SHOULD NOT keep a list for more than 24 hours.

How a sender learns the domain of a recipient is for the protocol carrying
the data to define. This document only defines how lists are published and
compared.

## Using lists (informative)

Each terms document decides whether a sender has to check lists before
passing data on. The following describes one way an intermediary can use
lists.

An intermediary passing labelled data from a sender to a recipient passes a
labelled element only where, for every TDL on the element, the sender's
list names the recipient and the recipient's list names the sender. Where
any of those lists does not name the other party, the intermediary leaves
the element out, with everything the element holds, and passes the rest of
the data unchanged. Data that carries no TDL passes as before.

## Inspecting a supply chain (informative)

Anyone can follow the lists to find the parties that state a TDL is in
their agreements.

1. Start with a TDL found on some data and the domain of the party that sent
   the data.
2. Read that party's list for the TDL.
3. For each domain in the list, read that domain's list for the same TDL,
   and keep the domains whose lists name the first party in return.
4. Repeat steps 2 and 3 for each domain kept, until no new domain is found.

The result is every party connected to the starting party through
agreements that both sides state incorporate the TDL. A domain that one
party names, but whose list does not name that party in return, shows an
agreement that only one side states.

## Security and privacy

- A list is a public statement, not proof of an agreement. A party that
  publishes a false list makes a false public statement, and the list is
  evidence against that party.
- Reading a list from a web page tells the party that publishes the list
  that the page was opened. Lists are better read by servers. A list read
  from a web page SHOULD be fetched without credentials, and only after any
  permission check the sender has to make before contacting that party.
- Other code on a web page can change a list held in the browser. A check
  made in a browser therefore guards against mistakes, not against a hostile
  page.
- A party removed from a list remains listed for any reader holding an
  earlier copy of the list, until that copy expires.

## Other approaches

Other ways to publish the same information exist, and can be used alongside
this one or instead of it.

- **A file at a fixed path outside `/.well-known/`**, as robots.txt and
  ads.txt use.
  [RFC 8820 section 2.3](https://www.rfc-editor.org/rfc/rfc8820.html#section-2.3)
  says "Specifications MUST NOT define a fixed prefix for their URI paths",
  and names registered well-known URIs as the exception, so a new
  specification cannot use such a path.
- **DNS TXT records.** These need no web server. However, a TXT record is
  made of strings of at most 255 bytes
  ([RFC 1035 section 3.3](https://www.rfc-editor.org/rfc/rfc1035.html#section-3.3)),
  a DNS message sent over TCP cannot exceed 65,535 bytes
  ([RFC 1035 section 4.2.2](https://www.rfc-editor.org/rfc/rfc1035.html#section-4.2.2)),
  and a list of many thousands of domains is longer than that. A web page
  cannot query DNS directly, and a new record name would need registering
  under [RFC 8552](https://www.rfc-editor.org/rfc/rfc8552.html).
- **A central register kept by the author of a terms document**, listing
  the parties that have accepted the terms. A register is simpler for
  readers, who make one request. However, someone has to keep the register
  and decide which parties appear in it. A register can also be built by
  following published lists.
- **ads.txt and sellers.json.** These files already let a buyer of
  advertising check a publisher and a seller from both sides. They are
  specific to advertising, and they record who may sell a publisher's
  advertising inventory rather than which terms documents an agreement
  incorporates.
- **Statements made in each exchange**, such as a recipient stating in a
  response that it has the terms. A statement of that kind arrives after the
  data has been sent, and comes from one side only.

### Relationship to `tdl-src`

The [Content Security Policy change](CSP.md) adds a `tdl-src` directive,
with which a domain tells a web browser the TDLs that domain accepts. A list
published under this approach says which other parties a party has a TDL in
an agreement with, and can be read by anyone. The directive and the lists do
not depend on each other.

## IANA considerations

The well-known URI suffix `tdl-verify` is not yet registered. A provisional
registration is to be requested in the IANA
[Well-Known URIs](https://www.iana.org/assignments/well-known-uris/)
registry, following
[RFC 8615 section 3.1](https://www.rfc-editor.org/rfc/rfc8615.html#section-3.1),
with these details.

- URI suffix: `tdl-verify`
- Change controller: to be confirmed
- Specification document: this document, published at a stable location to
  be confirmed
- Status: provisional
- Additional path components: the TDL with its leading `https://` removed,
  as described in [Where a list is published](#where-a-list-is-published)
- Media type of the resource: `text/plain; charset=utf-8`
