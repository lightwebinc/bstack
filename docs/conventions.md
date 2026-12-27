# Conventions

What every member has in common, so that an operator who runs one can run
the next, and a design review has one page to hold a new member to. Each
section states the convention, then where members still differ. A member
closes a difference at its next release and says so in its changelog.

## Pseudonymous first

**A principal is a key, and nothing more is ever required.** Publishing,
reading, authorizing and paying work with keys alone. A name, an
organization or a certificate is a claim a principal may add, to the
audience it chooses.

| Layer | The rule |
| --- | --- |
| Authentication | a party proves a key, by signature. No account, no registration, no shared secret a host keeps |
| Authorization | key equality, or a certificate a key issued to another key (borg). A name is never what a rule tests |
| Accounting | payment goes to an output derived for that payment; a host prices a question class, not a customer |
| Addressing | members address keys. A name (`user@domain`) is resolved at the edge, by the client, only when a person typed one |
| Records | where a context can be told apart (a zone, a site, an organization), the key in its records is derived for that context, so that two contexts are linked only if their owner publishes the link |
| Hosts | a design says what a host learns, and what anyone watching the plane or the chain learns, in its limits |

Where members stand:

| Member | The key in its records | Linkable across a principal's units |
| --- | --- | --- |
| bdns | a publisher key derived for the home, from a random context by default; the identity key appears in no chain | only by what the owner publishes |
| borg | keys derived from the wallet for each use: a principal's own organization root (`borg/principal/<name>`) and a member key per organization (`borg/member/<org>`); an organization is named by its hall and origin, not by a key | not across organizations: two see two unrelated keys of one person |
| bfinger | the identity key, by design: the record is that key's public statement | yes, it is one identity |
| bbox, blogs, bsecret, bstore, bweb | the identity key | yes: by the key |

The per-context keys bdns and borg use are the direction for the others.

## Commands

**Exit codes.**

| Code | Meaning |
| --- | --- |
| `0` | done, and whatever was read was verified |
| `1` | refused: a definite verdict that something does not verify, or is not there |
| `2` | usage or configuration: the command could not be run as written |
| `3` | undecided: a host or header source could not be asked, hosts disagree, or something needed is not mined yet. Nothing was decided; trying again may succeed |
| `4` and up | the member's own, each in its reference |

An outage is never reported as a refusal, and a refusal is never reported
as an outage.

Where members stand: bbox, borg and bsecret follow this. bfinger has no `3`
(transport faults exit `2`). blogs exits `2` when a host could not be
asked. bdns and beefcat number theirs differently (in bdns `1` is any
failure and `3` is "not mined yet"; in beefcat `3` is refused).

**Verdict words.** A reader's verdict is one upper-case word first on its
line, so a script can branch on it: `VERIFIED`, `REFUSED` (with a reason
code after a hyphen where the member has codes), `INCOMPLETE`, `DISAGREES`,
`WITHHELD`.

**Spending.** A command that spends coin says so in its help. A command
that cannot be undone (a kill, a sweep) sends nothing without `-yes`.
bfinger asks `-yes` of every command that spends.

**Configuration.** A command reads flags, then `<MEMBER>_<KEY>` in the
environment, then a `key = value` file in its home; an unknown key stops
it. A long-running service (a provider, a web node, a renderer) reads one
JSON file. A host module's settings are the engine's environment, under the
member's prefix.

**Two quorums, two names.** A *read quorum* is how many hosts must answer
alike before a reader believes them. A *publish quorum* is how many of a
publisher's hosts must hold a publication before it counts as published.
Today both are spelled `quorum`: it is the read quorum in bfinger
(default 1) and the publish quorum in bbox, borg and bsecret (default
`all`). New keys say which they mean.

**A home per principal, not per member** is the direction: one wallet,
outside the member and reached by the standard wallet interface (BRC-100),
funding and signing for every member. Today each member keeps its own home;
bbox, bdns, bfinger, blogs, borg, bsecret and bstore can keep the identity
key in an outside wallet, and borg builds every token of an organization
through it.

## Hosts

**One host.** The host is overlay-engine with the member's Go module
mounted. A member's host documentation leads with it.

**A verdict a host can read.** A module refuses an object with bcommon's
`module.Refused`, and says whether the refusal is final or only "not yet"
(a parent missing, a header the host does not hold yet). A host answers the
first as refused and never asks again; it answers the second as not yet,
and takes the object when it is offered again.

**Topics.** `tm_<member>...` and `ls_<member>`, registered in bcommon's
[registry](https://github.com/lightwebinc/bcommon/blob/main/docs/registry.md)
before first use. One topic per unit in a member whose hosts compete. Older
names that predate the rule stay as they are: `tm_finger` (bfinger) and
`tm_log_<stream>` (blogs).

**Metrics.** A module's families are `<member>_...`; a process beside the
host uses `<member>_<process>_...` (`bstore_provider_`, `bdns_render_`).
One family name means one thing: a module and a process never share one.

**Headers.** A host checks every proof against headers it received itself,
from a source its operator named. "Not found" from a header source is an
answer, and is kept apart from a source that could not be reached.

## Repositories

Every member's repository carries the same set, under the same names:

| File | What |
| --- | --- |
| `README.md` | what it is, the experimental warning, status and limits in brief |
| `QUICKSTART.md` | one machine, a stand-in chain, no coin, checked in CI |
| `CHANGELOG.md` | what changed for a user, release by release |
| `SECURITY.md`, `CONTRIBUTING.md`, `LICENSE`, `NOTICE` | as named |
| `docs/spec.md` | the records and rules, with the list of what is frozen |
| `docs/configuration.md` | every key, flag and variable |
| `docs/user-guide.md` | the commands, with their exit codes and verdicts |
| `docs/limits.md` | what it does not do, and what each party learns |
| `docs/host.md` | the module on overlay-engine |

Versions are plain semantic versions; anything a document tells a reader to
install names an exact one.
