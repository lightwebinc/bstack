# The family

A shared foundation, worn differently. Most members build from the
same parts: committed records on the multicast object plane, carriers
from funding trees, roots binding sub-stores, mined state only where
order matters, hosts as replicas, free base answers, and per-entity
chains as the serialization points. There is no coordinator and no
global lock anywhere in the family, and the delivery meter never
carries the money: payment shapes run from point-to-point legs to
bounties, multi-receiver splits, and flows an overlay itself settles.
Each member keeps the parts that serve it, departs where its problem
demands, and says so in its own specification.

The patterns themselves are stated in [patterns.md](patterns.md).

| Working name | The pattern it demonstrates |
| --- | --- |
| [bfinger](https://github.com/lightwebinc/bfinger) | versioned self-published state: a name resolves to a key, the key signs the state, every host answers with proof |
| [blogs](https://github.com/lightwebinc/blogs) | high-rate append: batches to many archives at once, per-interval completeness proofs, many producers with no coordinator |
| [bbox](https://github.com/lightwebinc/bbox) | a message box replicated by the plane: envelopes with structural postage, payments traveling inside them |
| [borg](https://github.com/lightwebinc/borg) | organizations: membership as certificates with real revocation, group changes totally ordered by a chain, keys that rotate on removal |
| [bsecret](https://github.com/lightwebinc/bsecret) | ciphertext-only hosts: grants, versions and rotations as mined facts an auditor verifies against headers alone |
| bchat | a proof on every message: a company, its auditor and its partner hold the same bytes by construction |
| [bstore](https://github.com/lightwebinc/bstore) | storage as a market: publish once, providers compete to hold, availability proofs as priced questions |
| [bweb](https://github.com/lightwebinc/bweb) | a web origin whose servers compete: a site published once, every byte proven before a browser is answered, servers racing to host it and paid on proof |
| [bdns](https://github.com/lightwebinc/bdns) | a zone its owner publishes: a chain of signed records every nameserver verifies whole before an ordinary DNS server answers |
| [bvpc](https://github.com/lightwebinc/bvpc) | a network's control plane as signed records: grants its owner signs, routes each gateway signs, one record kept for each name |

## The members

**bfinger** is the first member to ship: ask what `user@domain`
currently claims about itself and get an answer that proves itself, from
any host, with payments derivable from the identity that just proved
itself. Its repository carries the committed-record specification, the
first written down; members that use it cite it, and members that need
a different shape write their own.

**blogs** turns the shared foundation toward volume. Producers append signed,
numbered batches; every subscribed archive receives each batch at the
same moment; one anchor per interval commits the set, so any archive
proves completeness and any auditor proves time. A dropped batch is a
numbered hole filled from a sibling. Many producers, no coordinator.

**bbox** is the family's message box: envelopes addressed to a recipient,
replicated by the plane instead of parked on one server, retired by
receipts, priced structurally by postage. A payment can travel inside an
envelope and settle when the recipient claims it. bchat's direct messages
and payments ride it; carrying the other members' payment notices and
releases is designed.

**borg** gives the family its organizations. Each organization is one
chain of tokens, named by its hall and the output its first token spent,
never by a key, so every change to it has one unforgeable order. Its root
key can name a few signers with listed permissions, and a separate
recovery key can take the chain back. Membership is a grant that can
actually be revoked, and a group's key rotates when someone leaves rather
than lingering. Each group also publishes a receiving key, so anyone can
seal something to the group without being in it. Chat workspaces, secret
grants and delegations all stand on it.

**bsecret** stores secrets so that the hosts holding them learn nothing:
content is keyed before it is published, hosts hold ciphertext they
cannot distinguish from noise, and grants, versions and rotations are
mined facts. An auditor verifies the trail against block headers with no
cooperation from the operator.

**bchat** is team chat where the transcript defends itself: every message
carries a proof, every host of the workspace holds the same bytes, and a
company, its auditor and its partner can each run a host and agree by
construction. Private channels key their content per epoch; direct
messages and payments ride bbox.

**bstore** turns storage into a market. A writer puts an object on the
wire once; providers that subscribe to the bucket decide whether to hold
it, advertise their holding, and race for a bounty; anyone with an
interest in an object can buy it more time or a proof that it is still
held. Incumbent UHRP hosts join unchanged through
[bstore-bridge](https://github.com/lightwebinc/bstore-bridge),
which runs bstore's provider in front of one.

**bweb** is a web origin whose servers compete. A publisher puts a static
site into a bstore bucket with ordinary S3 tooling and anchors it; every
web node that asked for the site receives the same records and bytes,
holds every byte to its hash before serving it, and answers readers over
plain HTTP, free, behind the web server its operator already runs.
Servers race to host a site for a bounty, and are paid only after they
show they serve it.

**bdns** is DNS whose zones are published by their owners. A zone is a
chain of signed records; every operator that takes the zone receives each
change once, verifies the whole zone itself, and renders it for an
ordinary DNS server, which answers resolvers as it always has. Zones can
be signed with DNSSEC, and a child zone can be signed by several
operators at once, so a resolver validates whichever one answers. A second
key can guard a site's name, and a website's name answers only the web
servers its owner's rule admits and the nameserver has tested.

**bvpc** is the control plane of a virtual network. The owner signs a
network record and one grant for each member: a key, its prefixes and its
site. Each gateway signs a route record that says where its prefixes live,
and it is used only inside the grant the owner signed for that gateway's
key. Every record travels in a carrier that spends one stamp of its
signer; a host keeps one record for each name, the highest sequence it
took, and a reader that asks several hosts makes the same check on every
answer. Grants export as files an ordinary router reads. Its host is
`bvpc-engine`, overlay-engine built with the bvpc module.

## Beside the members

Two proofs of concept are built on bcommon and the patterns without being
members; neither publishes a committed record or runs a host module.
**[bflow](https://github.com/lightwebinc/bflow)** is pay-per-flow: a payer and a payee open a bilateral channel,
meter a service on both sides, settle the lower of the two cumulatives,
and commit the usage on chain by Merkle root. **[bgateway](https://github.com/lightwebinc/bgateway)** carries IP
packets in batches inside unmined carrier transactions, published once
onto the object plane and verified by every subscribed router with one
SPV check per funding tree and one signature per batch. Both repositories
are public.

## How the members lean on each other

The order is dependency, and it compounds. Every member is built on
bcommon, where the paying client and the payee side of a priced question
are built once. blogs proves the high-rate pattern the later members
reuse. bbox gives releases and payment notices a transport. borg gives
bsecret its membership, ordering and key rotation, and bchat its
organizations and private channel keys; bchat's direct messages and
payments travel by bbox. bstore-bridge is built on bstore. bweb serves
sites kept in bstore buckets and runs bstore's race for hosting instead
of holding, and delegates a site through a borg organization. bdns can
admit the servers behind a website's name by a permission a borg
organization grants, and tests them with bweb's serving challenge.

bfinger is live, and it is the first, not the template. Each member
stands on its own: its own repository, published when it ships, carrying
its own specification, its own user guide, its own patterns where the
shared language does not fit, and its limits stated in plain terms.
