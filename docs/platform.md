# The platform as built

What runs today, piece by piece, and how the pieces fit. The
[architecture](architecture.md) states the shape every member shares; this
page names the software that fills it, follows one publication through it,
and says where the stack is still unfinished. Everything here is a proof of
concept: it runs, it is measured, and its interfaces may still change.

## The pieces

```text
  publisher's command                              reader's command or browser
        │                                                     ▲
        │ submit                                              │ lookup, HTTP, DNS
        ▼                                                     │
  ┌───────────────┐   object plane    ┌───────────────┐   ┌───┴──────────────┐
  │ overlay-bridge│ ════════════════▶ │ overlay-bridge│──▶│ overlay-engine   │
  │ (facade)      │   (multicast)     │ (feed)        │   │ + member modules │
  └───────────────┘                   └───────┬───────┘   └───┬──────────────┘
                                              │ interest      │ loopback
                                              ▼               ▼
                                      interest-relay    application beside the
                                      or the edge       host: storage provider,
                                                        web node, zone renderer
```

| Piece | Repository | What it does | What it never does |
| --- | --- | --- | --- |
| The host | [overlay-engine](https://github.com/lightwebinc/overlay-engine) | admits what arrives on its own validity, stores it, answers lookups, repairs what it missed | propagate: it has no advertiser and no broadcaster |
| The bridge | [overlay-bridge](https://github.com/lightwebinc/overlay-bridge) | lands the plane on the engine's own submit route, serves the submit facade, checks and serves block headers, tells the edge which topics its engine wants | decide admission |
| The relay | [interest-relay](https://github.com/lightwebinc/interest-relay) | carries topic interest from hosts inside a network to the delivery edge | carry objects, unless asked to distribute |
| A member's module | each member, `module/` | a topic manager and a lookup service, compiled into the host | import the host |
| An application beside the host | bstore's provider, bweb's web node, bdns's renderer | holds bytes, serves a browser, renders a zone, using what the host admitted | trust the host without checking |
| The library | [bcommon](https://github.com/lightwebinc/bcommon) | the machinery members share, and the registry of their identifiers | name an application |

## One publication, end to end

1. A publisher builds a record and signs it. A state change is one mined
   token; the data rides a carrier that is never mined.
2. The publisher submits each object once, to a submit facade, named by
   topic.
3. The facade's own engine admits it and answers. The bridge then publishes
   it once onto the plane.
4. Every delivery edge with a consumer that asked for the topic delivers
   the object, complete and verbatim. Loss on the way is detected and
   repaired by the network.
5. Each receiving bridge hands the object to its engine. The engine checks
   every proof against headers that host received itself, asks the topic's
   module, and stores what the module admits.
6. A reader asks any host, or several, and checks the answer against its
   own headers.

No step has one host waiting on another. A host that was down pulls what it
missed from a peer afterwards, and checks it exactly as it checks an
arrival.

## Topics on demand

A host receives a topic only while it asks for it. That is topic interest,
and it is what lets a host carry thousands of small topics (one site, one
zone, one bucket) without anyone electing them ahead of time.

| Step | Who | How |
| --- | --- | --- |
| An application needs a topic | a web node asked for a new site; a provider took a new bucket | it asks the engine on its own host (bcommon `engineask`), over loopback |
| The engine carries it | overlay-engine | the topic and the module's own list entry are added while the engine runs; the ask lapses unless the application repeats it |
| The bridge announces it | overlay-bridge | it follows the engine's list and tells the hop above, a relay or the edge |
| The edge delivers it | the delivery edge | to exactly the consumers that asked |

Interest stops at the edge: the network between edges never hears it. The
protocol is the
[topic interest draft](https://github.com/lightwebinc/bsv-multicast/blob/main/docs/brc-223-topic-interest.md)
(BRC-223 as proposed; its wire is still version 0 and may change), and the
paper is _Topic interest_, listed in the [README](../README.md).

A competitive member names **one topic per unit**: a site, a zone, a
bucket, a stream. A host then carries only what it serves, and servers
compete for one unit at a time.

## Storage, then a web origin, then its name

Three members stack, each standing on the one below without sharing a
process with it.

| Layer | Member | Publishes | Who serves it | Stands on |
| --- | --- | --- | --- | --- |
| Bytes | [bstore](https://github.com/lightwebinc/bstore) | a bucket's records on one topic, its pieces on a second | storage providers that subscribed to the bucket | the host for the records; the plane for the pieces |
| A site | [bweb](https://github.com/lightwebinc/bweb) | a site record over a bucket, and hosting offers | web nodes, each proving every byte against the record before it answers a browser | a bstore bucket |
| A name | [bdns](https://github.com/lightwebinc/bdns) | a zone as a chain of signed records | nameservers, each verifying the whole zone before an ordinary DNS server answers | bweb's serving check, for a website's name |

A browser reaches a site through all three: an ordinary resolver asks a
nameserver that rendered the owner's zone, the answer names only web
servers the owner's rule admits and the nameserver has tested, and the web
node it lands on serves bytes it has already held to their hashes. None of
the three is an origin the others depend on at request time.

[bstore-bridge](https://github.com/lightwebinc/bstore-bridge) lets an
existing UHRP host join as a provider without changing it.

## Who may act: delegation through borg

An owner's key is the root of authority in every member. Where one key is
not enough, [borg](https://github.com/lightwebinc/borg) carries the rest:
an organization grants membership as certificates that can be revoked,
binds roles to members, and a member's request is decided against that
policy.

| Member | What it asks borg | Built |
| --- | --- | --- |
| bweb | may this key publish to this site (`bweb/write/<site>`) | yes |
| bdns | may this key's servers answer behind this name (`bdns/write/<domain>/<name>`) | yes |
| bsecret | is this key a member of the group this vault is keyed to | yes |
| bstore | may this key write to this bucket | no: writers are a list the owner anchors |
| bbox, blogs, bfinger | nothing | no |

## Who pays whom

Money never rides the plane as money, and the delivery meter never bills a
payment. Two models run side by side, for two different goods.

| Good | Who pays | Whom | How |
| --- | --- | --- | --- |
| Settlement | the publisher | miners | fees on each mined transaction; carriers are never mined |
| Delivery | each receiving host | its network operator | by delivered bytes, flat in the number of participants; the publisher does not pay for its audience |
| A base answer | nobody | | free and anonymous on every conforming host |
| A richer answer (history, proofs) | the asker | the host | a priced question class (bbox, borg, bsecret, bstore) |
| Holding an object over time | the publisher, or anyone who wants it kept | storage providers | a bounty providers race for, paid on proof of holding (bstore) |
| Serving a site over time | the publisher | web servers | a bounty servers race for, paid after they show they serve it (bweb) |
| A person or a service | the payer | the payee | a fresh output derived from the payee's key, beside the data |

So a host pays to receive, and earns from its readers; a provider or a web
server is paid by a publisher for work that goes on after delivery.
Delivery is never the thing a publisher pays for.

## Identity

A principal is a key. No member requires a name, an account or a
registration to publish, to read or to be paid. Names are a layer on top:
[bfinger](https://github.com/lightwebinc/bfinger) resolves `user@domain` to
a key for people who would rather type one, and an organization in borg can
vouch for its members. [conventions.md](conventions.md) states the rule and
where each member stands against it.

## What is not finished

| Seam | Today |
| --- | --- |
| Older quickstarts | the quickstarts of bbox, blogs and bstore, and bfinger's default self-host setup, still run the frozen TypeScript host on MySQL. The borg and bsecret quickstarts run the [overlay-engine image](https://github.com/lightwebinc/overlay-engine/pkgs/container/overlay-engine), and bfinger has an engine setup beside its default |
| One wallet | each member keeps its own home, key and coin unless it is given a wallet outside it (BRC-100): bfinger, bsecret, bdns and borg can use one, and borg builds every token of an organization through it. bbox, blogs, bstore and bweb cannot yet |
| One key per context | most members put a principal's one identity key in their records; bdns derives a publisher key for each home (from a random context by default, so its domains are not linked), and borg a member key for each organization |
| Headers | one header daemon, [bheaderd](https://github.com/lightwebinc/bheader), now serves a host's engine, its members and a desktop wallet from several independent sources; a member reads it only when its operator points the member at it |
| Topic interest | the protocol is [BRC-223](https://github.com/bitcoin-sv/BRCs/blob/master/transactions/0223.md), wire version 0, which carries no signature. A signed mode (each message signed by the announcing program's key) is built in bcommon's `interestsig`, overlay-bridge and interest-relay, and is not yet part of the BRC |
| Members' conventions | exit codes, configuration keys and metric names still differ between the first members and the later ones |

Each member's own limits are in its repository.
