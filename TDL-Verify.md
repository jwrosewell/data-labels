# TDL Verify

*This document describes one way for a party to publish which other parties
it has an agreement with that incorporates a terms document, so that anyone
can check both sides of the agreement. The approach supports the
[proposal](Proposal.md) but the proposal does not require the approach.
Other approaches can be used alongside this one or instead of it, and nothing
here changes how data is labeled with a Terms Document Locator (TDL).*

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this
document are to be interpreted as described in BCP 14
([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) and
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174.html)) when, and only
when, they appear in all capitals.

## Why publish lists

A TDL on data identifies the terms document the data is provided under. A
TDL does not show which parties have agreed to those terms. A sender may be
allowed to pass labeled data only to parties bound by the terms. A
recipient may need to show that the recipient was entitled to the data.
Anyone reviewing a supply chain wants to know which parties in the chain
have agreed to the terms.

This approach makes it possible for software authors to build solutions
that make it hard for parties to exchange labeled data by accident with a
party that has not agreed to the terms. Using the approach is optional, and
nothing stops parties exchanging data without the lists.

With this approach each party publishes, on its own domain, one list for
each TDL. A list names the domains of the parties with which the party that
publishes the list has an agreement that incorporates the terms document
the TDL identifies. When the lists that two parties publish for a TDL name
each other, both parties have stated the agreement. Each party also
publishes an index of every TDL the party supports, so that a reader who
knows only the party's domain can find all of the party's lists.

Transparency follows as a consequence. Because each party publishes its own
lists, anyone can start from one party and one TDL and follow the lists from
party to party. The supply chain whose agreements incorporate a terms
document becomes easy to inspect, and nobody has to keep a central list or
decide which parties appear on one.

The proposal's [TDL guidance](Proposal.md#tdl-guidance) says users of the
proposal may wish to publish "the TDLs that they share or use data under
such that they are easily inspectable by other market participants". This
document describes one way to publish, for each TDL, the parties that a
party has the TDL in an agreement with.

## Publishing a list

### Where a list is published

A party's list for a TDL is at a well-known URI
([RFC 8615](https://www.rfc-editor.org/rfc/rfc8615.html)) on the party's
domain, made by putting the TDL, with the leading `https://` removed, after
`/.well-known/tdl-verify/`.

| TDL | Party | The party's list |
| --- | --- | --- |
| `https://ex.io/eu-ads-v1.txt` | `publisher.example` | `https://publisher.example/.well-known/tdl-verify/ex.io/eu-ads-v1.txt` |
| `https://ex.io/eu-ads-v1.txt` | `ssp.example` | `https://ssp.example/.well-known/tdl-verify/ex.io/eu-ads-v1.txt` |

Anyone who fetches a list is a reader. The party that publishes a list and
every reader write the host of the TDL in lower case and copy the rest of
the TDL exactly.

Only a TDL that is an `https` URL with no user name, password, query or
fragment, whose host is not `index.txt`, and with no `.` or `..` segment in
its path, has a list. A client shortens a path that holds those segments,
which could take the address of a list outside `/.well-known/tdl-verify/`.
The host `index.txt` is left out so that no list's address meets the
address of the party's [index](#the-index-of-tdls-a-party-supports).

A list MUST be served over HTTPS.

### What a list contains

A list is plain text in UTF-8 with one domain on each line. A reader ignores
blank lines, anything from a `#` to the end of the line, white space at the
start and end of a line, and any line that is not a domain name. A domain is
written without a port or a trailing dot, and an internationalized domain
name is written in its ASCII form, the form that begins `xn--`.

```text
# Parties publisher.example has an agreement with that incorporates
# https://ex.io/eu-ads-v1.txt
ssp.example
exchange.example
```

A party SHOULD serve a list with the media type `text/plain; charset=utf-8`.
A reader MUST treat the body of a list as plain text whatever the file
extension in the list's URL or the `Content-Type` of the response. Many web
servers choose a `Content-Type` from the file extension, so a list for a TDL
ending in `.html` can be served as `text/html`.

A party that wants its lists to be read from web pages SHOULD serve the
lists with an `Access-Control-Allow-Origin` header that allows the pages to
read the lists.

### The index of TDLs a party supports

A party that publishes lists MUST also publish an index that names every TDL
the party supports, whether or not the party's list for the TDL names any
party yet. A reader who knows only a party's domain reads the index to find
the party's lists.

A party's index is at `https://<party>/.well-known/tdl-verify/index.txt`.

An index is plain text in UTF-8 with one TDL on each line. A reader ignores
blank lines, anything from a `#` to the end of the line, white space at the
start and end of a line, and any line that is not a TDL that has a list. A
TDL that has a list holds no fragment, so a `#` always starts a comment.

```text
# TDLs ssp.example supports
https://ex.io/eu-ads-v1.txt
https://ex.io/eu-meta-v3.txt
```

A party SHOULD serve an index with the media type
`text/plain; charset=utf-8`, and a reader MUST treat the body of an index as
plain text whatever the `Content-Type` of the response.

## What a list means

Each line is a statement by the party that publishes the list. A line naming
`ssp.example` in the list that `publisher.example` publishes for a TDL
states that `publisher.example` has an agreement with the party at
`ssp.example`, and that the agreement incorporates the terms document the
TDL identifies.

A reader treats two parties as having the terms document in an agreement with
each other only when each party's list for the TDL names the other party. A
line in one party's list alone shows nothing about the other party. The name
`tdl-verify` describes what a reader does, which is to compare the lists of
two parties.

A party is known by the domain on which the party publishes lists. A domain
in a list matches only the same domain, ignoring case, so a line naming
`ssp.example` does not cover `eu.ssp.example`.

Each line of an index is a statement by the party that the party supports
the TDL the line names. A reader who starts from a party's index reads the
party's lists only for the TDLs the index names.

## Reading lists

Anyone can read a list. A reader follows these rules.

- A reader MUST ignore a list that is not served over HTTPS.
- A reader MUST NOT follow a redirect.
- Only a response with status 200 (OK) holds a list. An error page served
  in place of a list therefore names no party.
- A response with status 404 (Not Found) or 410 (Gone) means the party
  publishes no list for the TDL. The reader MUST treat the list as naming
  no party at once, and MUST discard any copy of the list the reader holds.
- A fetch fails when the request cannot be completed, when the response is
  a redirect, or when the response has any status other than 200, 404 or
  410, such as a server error (500 to 599). A reader whose fetch fails while
  the reader holds a copy that has not expired MUST keep using the copy
  until the copy expires.
- A reader SHOULD NOT keep a list for longer than the HTTP caching headers
  of the response allow. Where the response carries no caching headers, a
  reader SHOULD NOT keep a list for more than 24 hours.
- Once a copy has expired, a reader whose fetch fails MUST treat the list as
  naming no party, unless the response that delivered the copy carried the
  `stale-if-error` directive
  ([RFC 5861 section 4](https://www.rfc-editor.org/rfc/rfc5861.html#section-4)).
  In that case the reader MAY use the copy for no longer than the number of
  seconds the directive gives, counted from when the copy expired.
- A reader that holds no copy and whose fetch fails MUST treat the list as
  naming no party.

A reader reads an index by the same rules. Where the rules say that a list
names no party, an index names no TDL.

How a sender learns the domain of a recipient is for the protocol carrying
the data to define. This document defines only how lists are published and
compared.

## Using lists (informative)

Whether a sender has to check lists before passing data on is left to each
terms document.

One way for an intermediary to use lists is to pass a labeled element from
a sender to a recipient only where, for every TDL on the element, the
sender's list names the recipient and the recipient's list names the sender.
Otherwise the intermediary leaves the element out, with everything the
element holds, and passes the rest of the data unchanged. Data that carries
no TDL passes as before.

## Inspecting a supply chain (informative)

Anyone can follow the lists from party to party in four steps.

1. Start with a TDL found on some data and the domain of the party that sent
   the data.
2. Read the list for the TDL that the domain publishes.
3. For each domain the list names, read the list for the same TDL that the
   named domain publishes. Keep the named domain where its list names the
   domain from step 2 in return.
4. Repeat steps 2 and 3 from each domain kept, until no new domain is found.

A reader who starts with a domain alone reads the domain's index, then
follows the steps for each TDL the index names.

The result is every party connected to the starting party through
agreements that both parties state incorporate the terms document. Where
one party's list names a domain whose own list does not name that party in
return, only one party states the agreement.

## Security and privacy

- A list is a public statement and not proof of an agreement. A false list
  is a false public statement, and is evidence against the party that
  publishes the list.
- Reading a list from a web page tells the party that publishes the list
  that the page was opened. Lists are better read by servers. A list read
  from a web page SHOULD be fetched without credentials, and only after any
  permission check the sender has to make before contacting the party that
  publishes the list.
- Other code on a web page can change a list held in the browser. A check
  made in a browser therefore guards against mistakes and not against a
  hostile page.
- A party removed from a list stays listed for any reader holding an earlier
  copy of the list until the copy expires, and for as long after that as the
  publisher's `stale-if-error` allows when a new fetch fails.
- Anyone who can write files under `/.well-known/` on a domain can publish
  lists in the name of the party that holds the domain.
- A reader that follows lists from party to party sends requests to every
  domain the lists name. Such a reader SHOULD limit how many lists the
  reader fetches, how many TDLs the reader reads from one index, and how
  large a list or an index the reader accepts.

## Other approaches

Other ways to publish the same information exist.

- **A file at a fixed path outside `/.well-known/`**, as robots.txt and
  ads.txt use.
  [RFC 8820 section 2.3](https://www.rfc-editor.org/rfc/rfc8820.html#section-2.3)
  says "Specifications MUST NOT define a fixed prefix for their URI paths"
  and gives registered well-known URIs as an exception, which rules out such
  a path for a new specification.
- **DNS TXT records.** These need no web server. However, a TXT record is
  made of strings of at most 255 bytes
  ([RFC 1035 section 3.3](https://www.rfc-editor.org/rfc/rfc1035.html#section-3.3))
  and a DNS message sent over TCP cannot exceed 65,535 bytes
  ([RFC 1035 section 4.2.2](https://www.rfc-editor.org/rfc/rfc1035.html#section-4.2.2)),
  which is too small for a list of many thousands of domains. A web page
  cannot query DNS directly. The records would also sit under a name
  beginning with an underscore, which would need registering under
  [RFC 8552](https://www.rfc-editor.org/rfc/rfc8552.html).
- **A central register kept by the author of a terms document**, listing
  the parties that have accepted the terms. A register is simpler for
  readers, who make one request. However, someone has to keep the register
  and decide which parties appear in the register. A register can also be
  built by following published lists.
- **ads.txt and sellers.json.** These files already let a buyer of
  advertising check a publisher and a seller from both sides. Both files are
  specific to advertising, and record who may sell a publisher's advertising
  inventory, not which terms documents an agreement incorporates.
- **Statements made in each exchange**, such as a recipient stating in a
  response that the recipient has agreed to the terms. A statement of that
  kind arrives after the data has been sent, and comes from one party only.

### Relationship to `tdl-src`

The [Content Security Policy change](CSP.md) adds a `tdl-src` directive,
with which a domain tells a web browser the TDLs that the domain accepts. A
list says which other parties a party has an agreement with that
incorporates a terms document, and anyone can read a list. The directive and
the lists do not depend on each other.

## IANA considerations

The well-known URI suffix `tdl-verify` is not yet registered. A provisional
registration is to be requested in the IANA
[Well-Known URIs](https://www.iana.org/assignments/well-known-uris/)
registry, following
[RFC 8615 section 3.1](https://www.rfc-editor.org/rfc/rfc8615.html#section-3.1),
with these details.

- URI suffix: `tdl-verify`
- Change controller: to be confirmed
- Specification document(s): this document, published at a stable location
  to be confirmed
- Status: provisional

This document defines the well-known URI for the `https` scheme only. The
additional path components are `index.txt` for a party's index, as described
in [The index of TDLs a party supports](#the-index-of-tdls-a-party-supports),
and the TDL with its leading `https://` removed for a list, as described in
[Where a list is published](#where-a-list-is-published). The media type of a
list and of an index is `text/plain; charset=utf-8`.
