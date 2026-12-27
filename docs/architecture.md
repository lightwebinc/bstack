# Architecture

The reference architecture every member of the family shares: four roles,
one plane in two postures, and a small set of objects that carry their own
proof between them. Each member's repository documents its own instance of
this shape; where a member departs from it, the member says so in its own
specification. The patterns named here are stated in full in
[patterns.md](patterns.md).

Two conventions hold in the diagrams. `══▶` is delivery by the plane, and
`─▶` is an ordinary connection. Anything marked designed is not built, and
is named so that nobody plans around it.

## The whole shape

```text
  publisher                                          reader
  ─────────                                          ──────
  wallet ─▶ build and sign                           resolve name ─▶ identity key, base URL
    ├─ settlement leg ─▶ ingress, node or arcade ─▶ miner ─▶ chain
    └─ object leg ─▶ submit endpoint                          │
                          │                                   │ header lane
                          ▼                                   ▼
                  ╔════════════════╗                    header store ─▶ reader's header source
                  ║  object plane  ║                          │
                  ║  (or unicast)  ║                          │ chain tracker
                  ╚═══════╤════════╝                          │
             ╔════════════╬════════════╗                      │
             ▼            ▼            ▼                      │
          host A       host B       host C  ◀─────────────────┘
          engine, topic manager, lookup service
             │            │            │
             └────────────┴────────────┴─▶ lookup answers as BEEF ─▶ reader
```

The publisher never talks to a host's lookup route and the reader never
talks to the publisher. Everything between them travels as objects that
carry their own proof, which is why a host can be swapped, added or lost
without anyone reconfiguring anything.

## The four roles

| Role | Holds | Talks to | Never needs |
| --- | --- | --- | --- |
| Publisher | its keys, its coin, the secrets its records commit to | a settlement leg, a chain view for proofs, one submit endpoint | any host's lookup route, any reader |
| Plane | nothing of record | publishers at ingress, subscribed hosts at egress | to parse past an object's leading marker |
| Host | the admitted objects, indexed per topic | the plane (or publishers, over unicast), readers, its header source | another host (a peer is used only to repair what this host missed) |
| Reader | a header source it chose, and, where a member pins keys, its pin file | a domain's discovery documents, any host, its header source | the publisher |

The reader is stateless apart from its pin file. The host's storage is the
only state in the system that is not on the chain or in the publisher's
own files, and it is a replica: nothing one host knows could not have been
received by another off the same plane.

## The plane, in two postures

### Multicast: the BEEF object plane

The publisher submits an object once, named by topic, and the plane
delivers it to every subscribed host, complete and verbatim, proofs intact.
Loss is detected and repaired by the network. On the host's side a bridge
terminates delivery and hands the object to an unmodified engine through
the submit interface the engine already serves; the same bridge serves a
submit facade that admits locally and then publishes once onto the plane.

```text
   up                                            down
   publisher ─▶ facade (POST /submit)            plane ══▶ bridge feed ─▶ POST /submit ─▶ engine
                  ├─▶ local engine (real answer)       ══▶ bridge feed ─▶ POST /submit ─▶ engine
                  └─▶ one publication ══▶ plane        ══▶ ...
```

The engine's own propagation is switched off in this posture: the plane is
the propagation. Without it, every host that admits an object re-submits it
to every other, and between N hosts one object crosses the network on the
order of N squared times. The bridge is
[overlay-bridge](https://github.com/lightwebinc/overlay-bridge), and the
design is in _The overlay bridge_ (Papers, in the [README](../README.md)).

The plane carries three things a member uses:

| Plane piece | Standard | What a member uses it for |
| --- | --- | --- |
| Object lane | BRC-148, BRC-149 | every object a publisher submits, delivered to every host of the topic |
| Header lane | BRC-135 | bare block headers, checked for work by the bridge and served as a chain tracker |
| Submit facade | BRC-22 | the publisher's one submission, forwarded to a local engine and then published once |

### Unicast: peer to peer to each host

Every pattern runs without the plane. The publisher submits to a host's own
BRC-22 submit route over an ordinary connection, and the host admits the
object exactly as it would a delivered one. Reaching more hosts is then
more submissions, or the overlay's own propagation between hosts. The one
hard dependency in this posture is a good block-header source; the plane
adds reliable distribution with global reach, and nothing in the objects,
the host modules or the reader changes between the two.

## The overlay host

A host is a released overlay services engine with a member's module mounted
on it. The module is a topic manager (BRC-22), which decides what the host
admits, and a lookup service (BRC-24), which answers questions about what
was admitted.

```text
   delivered or submitted BEEF
            │
            ▼
   engine ─▶ topic manager ──── admits outputs on their own validity,
     │           │               retains the coins a submission spends
     │           ▼
     │      lookup service ──── indexes admitted outputs, answers question
     │                           classes, refuses a question with an
     │                           unknown member
     ▼
   chain tracker ─▶ header source this host chose (bheaderd beside it)
```

The host is [overlay-engine](https://github.com/lightwebinc/overlay-engine):
the released Go engine with storage, verification, repair between hosts and
metrics around it, and every member's module compiled in and chosen by
configuration. The module never imports the engine. It is written against
bcommon's `module` package, an engine-neutral contract: topic managers,
lookup services, the host a module is built against, restore, ordered
replay, and the refusal a host reads a manager's verdict by. Every member
ships a Go module under `module/`.

The first members were built on a TypeScript reference host, and bfinger,
bbox, borg, bsecret, blogs and bstore still carry that module under `host/`,
held to the same vectors as the Go one. It is frozen: it takes fixes only,
bweb and bdns never had one, and it is not the host to start on.

Three properties of every conforming host:

- **Admission is on validity, never on origin.** An object is admitted
  because its proofs check against the host's own headers and its topic
  rules pass, whoever submitted or delivered it.
- **A lookup service rebuilds itself.** The engine does not replay past
  admissions into a lookup service on start, so a module that keeps an
  index in memory offers a restore that the host calls before it serves.
- **The base question is free.** A price attaches to a question class,
  never to part of an answer, and the base classes are priced zero on
  every conforming host.

The contract, with a module written from nothing, is in overlay-engine's
[docs/modules.md](https://github.com/lightwebinc/overlay-engine/blob/main/docs/modules.md).
[platform.md](platform.md) follows one object through the host and its
neighbors as they run today.

## The committed record

The committed record is the shared starting shape for state that an overlay
keeps. It was first written down as
[bfinger's specification](https://github.com/lightwebinc/bfinger/blob/main/docs/committed-record.md);
members that use it cite it, and members that need a different shape write
their own.

| Object | Mined | On the plane | What it is |
| --- | --- | --- | --- |
| Record `S` | no | inside the carrier | the state, as canonical bytes the member's schema defines |
| Carrier `K` | never | yes, as BEEF | a transaction whose fee is zero and whose lock time is a century away, carrying `S` in its output |
| Commitment `C` | in the token | in the token | `C = txid(K)`, a 32-byte name for exactly those bytes |
| State token `O` | yes | yes, as BEEF | a tagged PushDrop output `[tag, C]`; each update spends the previous token |
| Funding tree `F` | yes | yes, as BEEF | one transaction with M small outputs; each carrier spends one |

```text
   funding tree F (mined)
     ├── out 0 ──▶ carrier K1 (never mined) ── carries S1
     ├── out 1 ──▶ carrier K2 (never mined) ── carries S2
     └── ...
                          ▲                          ▲
                          │ C1 = txid(K1)            │ C2 = txid(K2)
   token O1 (mined) ──spends──▶ token O2 (mined) ──spends──▶ ...
```

What each piece buys:

- **The token is the order.** Tokens form a chain per entity, each spending
  the last, so history cannot fork and double-spend protection does the
  work that version vectors do elsewhere. A few hundred bytes reach a block
  per update, and the record never does.
- **The carrier is the name, the proof and the lever.** Its transaction id
  names the bytes; it is provable by ordinary SPV through the mined funding
  output it spends; and spending that funding output some other way makes
  the carrier a double spend, which conforming hosts drop. That spend is the
  kill switch: one mined transaction retracts a record, or everything a tree
  funded.
- **The funding tree is postage.** No unspent output, no publication: rate
  limiting is structural, and every object is one proven parent plus one
  Merkle proof, constant in size.

A transition is one mined transaction and two plane objects, the carrier and
the token, both admitted by the same topic manager. A record may also carry
a witness commitment, the hash of a secret the next transition must reveal,
and roots over whole sub-stores of further carriers, so one small record
vouches for a large body of content.

Members vary the shape where their problem demands. The interval anchor,
one mined root per interval over many unmined objects, is the designed
shape for high-rate streams.

## Publishing: two legs that never share a socket

```text
   publisher
     ├─ settlement leg: one mined transaction ─▶ tcp: bare EF to an ingress
     │                                        ─▶ rpc: hex to a node
     │                                        ─▶ arcade: an arcade installation
     │     └─ proof: waited for, or collected later and published again
     │
     └─ object leg: Atomic BEEF, one topic per POST ─▶ submit endpoint
```

The settlement leg carries a transaction to a miner; the object leg carries
a BEEF to a topic. The plane's ingress fixes a stream's grammar from its
first bytes, so a BEEF written down a settlement socket does not fail
loudly, it poisons the stream. bcommon's `publish` package offers no call
that accepts both. A carrier is never given to the settlement leg.

The proof for a mined transaction is either waited for before publishing
or collected afterwards; when it is collected later, the proven BEEF is
submitted once more and every host verifies the path against its own
headers. A leg that acknowledges nothing (the bare ingress) cannot be used
without waiting, because there the proof is the only evidence the
transaction was taken at all.

## Reading

```text
   reader
     ├─ discovery: https://example.com/manifest.json ─▶ resolve endpoint, lookup base URL
     │             (BRC-169, BRC-180; https only, no fallback)
     ├─ host set: every address behind the base URL ─▶ ask one, or N for a quorum
     ├─ lookup: POST /lookup, one question class ─▶ answer as BEEF (BRC-24)
     └─ verify: proofs against its own headers, then signatures, then the
                member's own rules (sequence, witness, validity window, pin)
```

A domain's manifest names one base URL per service. The replica set lives
at that name, in DNS, and the reader resolves every address behind it. A
reader may ask several hosts and compare, and disagreement is surfaced,
never hidden: bfinger refuses a name whose replicas disagree
(`REFUSED-FORK`) rather than choosing one.

Where a member binds a name to a key, the reader pins the key on first
contact and refuses a changed key unless a rotation signed by the pinned
key names the new one. Without the pin a host could swap the key it answers
with, and every signature check would faithfully verify the impostor.

## Header sources and sovereign verification

Every object carries its Merkle proofs. Every host and every reader checks
them against block headers it received itself, never against headers
supplied by whoever answered the lookup, because then the same party
supplied both the claim and the yardstick.

```text
   several independent sources       ──▶ bheaderd: every header checked,
   (bulk files, chaintracks services,     the chain with the most work kept
    WhatsOnChain, a Teranode node,         │
    the header lane)                       │  GET /v1/tip
                                           │  GET /v1/root/{height}
                                           │  GET /v1/header/{hash}
                                           │  chaintracks v2 routes
                                           │
                                           ├─▶ engine chain tracker (every admission)
                                           ├─▶ bridge (follows it, checks every header again)
                                           ├─▶ reader header source (every proof checked)
                                           └─▶ a BRC-100 wallet ("ChainTracks URL")
```

[bheaderd](https://github.com/lightwebinc/bheader) is one small daemon per
host. A source only proposes headers: one that lies is refused, and more
kinds of source make withholding harder.

| Consumer | Where its headers come from |
| --- | --- |
| Overlay host | its chain tracker, pointed at the `bheaderd` on the same host, or at a bridge's header read API |
| Bridge | its own header lane, checked against a minimum-work floor, anchored and re-anchored from a header service its operator trusts; or the whole chain, every header checked by the bridge itself, following `bheaderd` or another chaintracks source (`-header-source`) |
| Reader | a header source it names itself, or the member's default on mainnet and testnet; bcommon's `headers` package is a chain tracker over `bheaderd` or a bridge's header read API, a chaintracks service (`chaintracks:URL`, or `arcade:URL` for the bare answers `bheaderd` and Arcade give), a block-headers-service (`bhs:URL`), public WhatsOnChain (`woc:main`), or the headers a BRC-100 wallet follows (`wallet:URL`) |

Three rules hold everywhere:

- **No default deployment.** A host and a submit endpoint have no default
  in any member, because a default would send questions, or objects, to a
  party nobody chose. A member's header source defaults, on mainnet and
  testnet only, to public WhatsOnChain, every header checked for its proof
  of work; an overlay host's has no default. A source you run is the
  stronger choice, and a named one always wins.
- **Not found is not an error.** A header source that does not yet hold a
  height answers 404, and that is distinct from an unreachable one;
  collapsing the two would make an outage look exactly like a forged
  proof.
- **SPV proves inclusion, not absence of a spend.** A reader with no host it
  trusts still needs an index to prove an output unspent, and each member
  says so rather than implying otherwise.

## The payment leg

The delivery meter never bills a payment, and a payment never rides the
object plane as a payment. Money moves beside the data.

| Shape | What moves | Where it exists today |
| --- | --- | --- |
| Point to point | a fresh output derived from a verified identity key (BRC-29), plus a notice the recipient claims it with | built in bfinger (`pay`, `receive`); notice delivery is by hand until a message box carries it |
| Priced question class | a price in front of a question other than the base one | built: bcommon `payee` (BRC-105 payee side) and the host module's priced classes, used by bbox, bchat, borg, bsecret and bstore |
| Keyed content | ciphertext on the plane, a payment that releases the key (BRC-369) | key handling built in bcommon `keyed` (used by bsecret); the paid key release is designed |
| Payment in an envelope, bounty, multi-receiver split | a payment carried by a record and settled when claimed, raced or divided | built in bbox (a payment travels inside an envelope, unbroadcast, for the recipient to internalize) and in bstore and bweb (providers race for a bounty to hold an object, servers to host a site); the multi-receiver split is designed |

What each party pays, in every member that publishes. Delivery is metered
on elected volume, flat in the number of participants, and each tier
monetizes the audience it owns.

| Flow | Who pays | For what |
| --- | --- | --- |
| Settlement | the publisher | miner fees on each mined transaction; carriers are never mined and pay nothing |
| Object leg | nobody | a submission to one endpoint |
| Delivery | each receiving host | delivered bytes; the publisher does not pay for its audience |
| Base lookup | nobody, on any conforming host | reads are free and anonymous at the floor |
| A payment | the payer | the amount, plus one miner fee |

## Where bcommon fits

```text
   member (bfinger, ...)
     │ Go: pins an exact bcommon tag
     │ TS: host module bundles
     │     @lightwebinc/bcommon
     ▼
   bcommon ─▶ go-sdk (one dependency)
     └─ docs/registry.md: every member's
        protocols, tags, magic, topics,
        baskets
```

**bcommon** is the machinery members choose to share, public and
application-neutral: an application supplies its schema, derivation, tags
and wallet profile as parameters, and nothing in the library names one.
Its main packages line up with the roles:

| Role | bcommon packages |
| --- | --- |
| Publisher | `cbor`, `record`, `commit`, `store`, `pushdrop`, `carrier`, `keyed`, `mint`, `feepolicy`, `funding`, `bwallet`, `wirewallet`, `publish`, `producer`, `chainview`, `unicast`, `nodeapi` |
| Host module | `module` (Go): the engine-neutral contract a Go engine host compiles in, with `replay` (the walk behind a module's ordered replay) and `termsroute` (the terms route in Go); `@lightwebinc/bcommon` (TypeScript): canonical CBOR, store refs, the reader's derivation, field signatures, the funding and carrier decodes, the engine interfaces a module satisfies; `@lightwebinc/bcommon/host`: the terms route, its budgets, payment acceptance and the payee ledger |
| Reader | `resolve`, `hostset`, `lookup`, `headers`, `verify`, `guard`, `knownkeys`, `chaintoken`, `chirp`, `termsafe`, `sanitize`, `authz` |
| Application beside a host | `engineask`: an application's ask that the overlay engine on its host carry its topics |
| Payments | `purse`, `heldpay` (the payer); `payee`, `payeecmd`, `acceptance` (the payee) |
| Tests | `goldentest`, `testchain` |

One line on each package is in
[bcommon's package table](https://github.com/lightwebinc/bcommon#readme).

It has one direct dependency, go-sdk, at an exact version, and its tests
compare its output byte for byte with vectors from an independent
generator. It also holds the registry of the identifiers members put on
chain, so that no two collide. Every member is built on it.

## Standards in play

The foundations are ratified open BRC standards; nothing here needed a new
consensus rule or a proprietary protocol.

| Area | Standards |
| --- | --- |
| Self-proving objects | BRC-62, BRC-74, BRC-95, BRC-96 |
| Overlay state | BRC-22, BRC-24, BRC-88 |
| Keys and wallets | BRC-42, BRC-43, BRC-100 |
| Outputs and carriers | BRC-48 (PushDrop), BRC-60 (the non-final device) |
| Discovery | BRC-169, BRC-180 |
| Payments | BRC-29 |
| Keyed content | BRC-369 |
| Lookup markets | BRC-178 |
| The object plane | BRC-148, BRC-149, and BRC-135 for the header lane |

Each member's repository lists the standards it implements, where in the
code, and which are designed and not built.

## Glossary

Some words mean different things in different members' documents.

| Term | Meanings |
| --- | --- |
| gateway | bgateway's IP gateway, carrying packets in batches over the plane (a proof of concept beside the family, not a member); bstore's S3 gateway, which speaks the S3 API in front of a bucket; blogs' read gateway, which serves the Loki API to Grafana and other Loki clients, marking every line verified or not |
| bridge | [overlay-bridge](https://github.com/lightwebinc/overlay-bridge), the plane-to-overlay bridge that feeds delivered objects to an engine and serves the submit facade and header read API; distinct from [bstore-bridge](https://github.com/lightwebinc/bstore-bridge), the UHRP adapter that lets an existing UHRP host join bstore unchanged |
| posture | bstack's word for how a member runs: on the plane, or over plain unicast. Member documents say "mode" or "plane" for the same choice (for example "without the plane"); the bridge's `feed` and `all` are its own modes |
| topic | a topic manager's name, `tm_<name>`, with its lookup service `ls_<name>`. A topic any user can create carries an entropy suffix chosen once at creation, `tm_<app>_<name>_<suffix>` (for example `tm_bbox_<name>_<suffix>`), and a reader holds the whole name; see [bcommon's registry](https://github.com/lightwebinc/bcommon/blob/main/docs/registry.md) |
