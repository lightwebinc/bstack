# bstack

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

> [!WARNING]
> **Experimental software.** bstack is the applications and patterns built on
> [BSV Layered Multicast](https://github.com/lightwebinc/bsv-multicast). Everything here is
> published to be built on and improved. Interfaces, formats and behavior may change rapidly
> between releases; pin an exact version of anything you depend on.

A pattern language for BSV overlay applications, and the family of applications
built from it.

Most of a modern application stack exists to do two jobs the application never
asked for: copying data to everyone who needs it, and getting strangers to trust
what arrives. bstack applications are built so that neither job exists. State is
carried by Bitcoin transactions that prove themselves; a multicast network
delivers each publication, once, to every host that subscribed to it; hosts are
interchangeable replicas competing on service; and readers verify what they are
handed instead of trusting whoever handed it over.

![A publisher, the network, overlay hosts and a reader, and beneath them the patterns, the members, the shared library and the host they run on](docs/figures/stack.svg)

```text
                     ┌───────────┐
                     │ publisher │
                     └─────┬─────┘
                           │  one flow, up
                           ▼
        ┌────────────────────────────────────┐
        │          the object plane          │
        │        (multicast delivery)        │
        └────┬─────────────┬─────────────┬───┘
             │             │             │  every subscribed host,
             ▼             ▼             ▼  at the same moment
        ┌────────┐    ┌────────┐    ┌────────┐
        │ host A │    │ host B │    │ host C │
        └────┬───┘    └────┬───┘    └────┬───┘
             │             │             │  lookups, any host
             ▼             ▼             ▼
  readers, verifying against headers they received themselves
```

Four roles, and the pairs you would expect to be coupled never need to touch.
The **publisher** signs state and submits it once. The **network** delivers it.
A **host** indexes what arrived and answers questions. A **reader** asks any
host, or several, and checks everything against block headers it received
itself. Publishing never involves a host directly, reading never involves the
publisher, and no host depends on another to receive, to verify or to answer.
(A host that was down may pull what it missed from a peer; that is repair,
checked like any other arrival, and nothing waits on it.) That separation is a property of
delivery, not a wall between the parties: a reader can always approach a
publisher directly, to arrange exclusive access to keyed content, for instance.
Nothing in delivery or verification ever depends on that contact happening.

## The patterns in brief

- **Mine the state, not the data:** a few hundred bytes reach the chain per
  update; the data rides transactions built never to be mined, so a retraction
  is real.
- **Publish once:** one submission reaches every subscribed host at the same
  moment, complete and verbatim; reliability is a network feature.
- **Unicast works today:** the same objects travel peer to peer to each host,
  with a good block-header source as the only hard dependency; multicast adds
  reliable, global distribution.
- **Hosts are replicas by transport:** no replication protocol, no coordinator,
  no origin server; adding a host is a subscription the publisher never learns
  about.
- **Verification is sovereign:** every object carries its proofs, checked
  against the reader's own headers; a wrong answer is caught by arithmetic, not
  reputation.
- **Users ride free, and paid content sits above the floor:** publishing costs
  miner fees only, the base answer is free and anonymous everywhere, and richer
  questions, history, proofs and keyed content are open to pricing.
- **Receivers pay commodity rates:** delivery is metered on elected volume, flat
  in the number of participants.
- **Money moves beside the data, in any shape the design earns:** the delivery
  meter never bills a payment; legs run from point to point to bounties,
  multi-receiver payments and flows an overlay's own rules settle.

[docs/patterns.md](docs/patterns.md) states all twelve patterns with their
mechanics and limits. These are design patterns, shared by the members. The
numbered briefs published at <https://1bsv.net/patterns.html> ("Pattern 001"
and on) are a different series: one brief per application, each showing the
design patterns at work in it.

## The family

Each member stands on its own, with its own repository, specification and
patterns where its problem demands them; the patterns are a shared language, not
a mold. bfinger shipped first, and it is only that: the first. Repositories are
published as each member ships.

| Member                                            | One line                                                                                                                    | Status                                                   |
| ---------------------------------------------------| -----------------------------------------------------------------------------------------------------------------------------| ----------------------------------------------------------|
| [bfinger](https://github.com/lightwebinc/bfinger) | ask what a name claims about itself, get an answer that proves itself                                                       | repository (public); live on mainnet, with a public host; [Pattern 001](https://1bsv.net/patterns/bfinger.pdf) |
| [blogs](https://github.com/lightwebinc/blogs)     | append-only streams to many archives at once, with per-interval completeness proofs; a verifying logging backend: syslog, OpenTelemetry and Loki push in, Grafana out | repository (public); [Pattern 005](https://1bsv.net/patterns/blogs.pdf) |
| [bbox](https://github.com/lightwebinc/bbox)       | a message box replicated by the network, with payments traveling inside envelopes | repository (public); [Pattern 002](https://1bsv.net/patterns/bbox.pdf) |
| [borg](https://github.com/lightwebinc/borg)       | organizations: membership with real revocation, group changes in an unforgeable order, keys that rotate when someone leaves | repository (public); [Pattern 003](https://1bsv.net/patterns/borg.pdf) |
| [bsecret](https://github.com/lightwebinc/bsecret) | secrets whose hosts hold only ciphertext, with grants and rotations as facts an auditor verifies | repository (public); [Pattern 004](https://1bsv.net/patterns/bsecret.pdf) |
| bchat                                             | team chat with a proof on every message, from a terminal or a browser; direct messages and payments ride bbox | built (repository private); not under active development |
| [bstore](https://github.com/lightwebinc/bstore)   | storage as a market: publish once, providers compete to hold and serve, readers prove every byte; an existing UHRP host joins through [bstore-bridge](https://github.com/lightwebinc/bstore-bridge) | repository (public); [Pattern 006](https://1bsv.net/patterns/bstore.pdf) |
| [bweb](https://github.com/lightwebinc/bweb)       | a web origin whose servers compete: publish a site once, every web server proves every byte before it answers a browser, and servers race to host it, paid on proof | repository (public); [Pattern 007](https://1bsv.net/patterns/bweb.pdf) |
| [bdns](https://github.com/lightwebinc/bdns)       | a DNS zone its owner signs and every nameserver proves before it answers; a website's name answers only the servers its owner's rule admits | repository (public); [Pattern 008](https://1bsv.net/patterns/bdns.pdf) |

One shared piece sits beside the members:

| Piece                                             | What it is                                                                                                                                                              | Status                                        |
| ---------------------------------------------------| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------| -----------------------------------------------|
| [bcommon](https://github.com/lightwebinc/bcommon) | the Go library, with a TypeScript package for host modules, that carries the machinery members choose to share, and the registry of every member's on-chain identifiers | repository (public); pre-1.0, pin an exact tag |

The members run on a host, and reach it over the network through a bridge:

| Piece | What it is | Status |
| ----- | ---------- | ------ |
| [overlay-engine](https://github.com/lightwebinc/overlay-engine) | the Go overlay host: it mounts each member's Go module (topic manager and lookup service) | repository (public) |
| [overlay-bridge](https://github.com/lightwebinc/overlay-bridge) | lands the object plane on an unmodified overlay engine, and announces the topics its engine wants | repository (public) |
| [interest-relay](https://github.com/lightwebinc/interest-relay) | relays topic interest from hosts inside a network to its edge | repository (public) |
| [bheader](https://github.com/lightwebinc/bheader) | `bheaderd`, the block header tracker a host runs once: it checks every header itself, keeps the chain with the most work, and answers hosts, members and BRC-100 wallets on loopback | repository (public) |
| [overlay-blueprints](https://github.com/lightwebinc/overlay-blueprints) | the TypeScript reference overlay host the first members were built on; frozen, and not the host to start on | repository (public) |
| [beefcat](https://github.com/lightwebinc/beefcat) | netcat for the plane: a file through unmined carriers, from one command to another; a tool, not a member | repository (public) |

Two proofs of concept stand beside the members, on the same library and
patterns, and are not members:

| Project | One line | Status |
| ------- | -------- | ------ |
| bflow | pay-per-flow: bilateral payment channels that settle what two independent meters agreed, with usage committed by Merkle root | proof of concept (repository private); not under active development |
| bgateway | IP packets in batches inside unmined carrier transactions, delivered over the object plane to verifying routers | research prototype (repository private); not under active development |

[docs/family.md](docs/family.md) maps each member to the patterns it
demonstrates and to the members it leans on.

## Where the network fits

These are applications. They use a BSV multicast network (the BEEF object plane,
a bridge's submit facade and header lane, overlay hosts' lookup routes) and are
not part of it. They do not require it to exist: every pattern runs over plain
unicast to the hosts, peer to peer, with a good block-header source as the only
hard dependency. The network is what makes distribution reliable and global.

## Documentation

- [The platform as built](docs/platform.md): the pieces that run today and
  how they fit: the host, the bridge, topic interest, storage to web to DNS,
  delegation, and who pays whom
- [Conventions](docs/conventions.md): what every member's commands, hosts,
  metrics and identities have in common, and where a member still differs
- [Architecture](docs/architecture.md): the reference architecture every member
  shares: the four roles, the plane in both postures, the overlay host and its
  module, the committed record, header sources and sovereign verification, the
  payment leg, and where bcommon fits
- [Configuration](docs/configuration.md): what a member deployment needs,
  whichever member it is: header source, host set and quorum, wallet, topics,
  submit endpoints, lookup routes, and each member's own configuration reference
- [Getting started](docs/getting-started.md): read a record end to end, publish
  one, run a host module on an overlay host, and add a new member
- [Patterns](docs/patterns.md): the twelve patterns, each with intent,
  mechanics, what it buys and its limit
- [Family](docs/family.md): the members, the pattern each demonstrates, and how
  they lean on each other

## Papers

- _The overlay object plane: publish BEEF once, and every overlay hears_:
  <https://1bsv.net/papers/overlay-object-plane.pdf>
- _The overlay bridge: an unmodified engine on the object plane_:
  <https://1bsv.net/papers/overlay-bridge.pdf>
- _Topic interest: a host says what it wants now, and the fabric never hears it_:
  <https://1bsv.net/papers/topic-interest.pdf>
- _The data carrier_: <https://1bsv.net/papers/data-carrier.pdf>
- _Sharding the object plane_:
  <https://1bsv.net/papers/object-plane-sharding.pdf>
- _Data provenance at world scale_:
  <https://1bsv.net/papers/storage-scale-economics.pdf>
- The application briefs, Pattern 001 and on: <https://1bsv.net/patterns.html>
- _The bstack: publish once, prove everything, and let users ride free_:
  <https://1bsv.net/papers/bstack-patterns.pdf>, with a plain-language
  overview: <https://1bsv.net/papers/bstack-overview.pdf>

---

**Lightweb Inc.** · [lightweb.net](https://lightweb.net) ·
[1bsv.net](https://1bsv.net)

_Unbounded Solutions for a Small World™_

_© 2026 Lightweb Inc. Licensed under the [Apache License 2.0](LICENSE). This
architecture is in rapid development; everything here is subject to change
without notice._
