# Clustering

## The contract

**The cluster hides where an object lives. It never hides that its owner failed.**

Latency and memory access can be papered over; partial failure and concurrency cannot ([Waldo et al.](https://waldo.scholars.harvard.edu/publications/note-distributed-computing)). Clusters that hid failure died — Sprite's process migration, openMosix, Kerrighed, OpenSSI. Clusters that exposed it lasted: VMScluster runs 96 nodes with uptimes of 16 years and more, and its lock manager hides where a resource lives but releases a dead member's locks so survivors run their recovery code ([HPE OpenVMS docs](https://h41379.www4.hpe.com/doc/731final/4477/4477pro_003.html)). Kubernetes succeeded for the same reason: pods die, addresses change, and clients retry.

## One channel protocol from core to rack

- The shared-memory ring plus notification that connects two cores is the same protocol that connects two hosts, with different latency and failure parameters. **Local is the degenerate case of remote.**
- Clustering is in the object protocol from the first line because transparency off the everyday path rots. Sprite's authors reported that "changes to the rest of the kernel breaking migration when it wasn't used regularly enough to catch problems" was their worst problem ([Douglis & Ousterhout](https://discmaster.textfiles.com/file/16861/Sprite%201984%20-%201993.iso/papers/proc-mig-status.ps/proc-mig-status.pdf)).
- So every test runs on a simulated multi-node cluster, and the test suite migrates every object at least once ([assurance.md](assurance.md)).
- The protocol batches compound operations ([objects.md](objects.md)).

## Remote references

- A capability can designate an object on another node. Locally it is a capability to the node's **courier** service, which holds a leased reference to the remote object.
- Invoking a remote object can return explicit errors: owner unreachable, lease lost. These arrive on the same "callee gone" path every call already has ([objects.md](objects.md)).
- Cross-node revocation is bounded by lease expiry.

## Ownership

- **Every mutable object has exactly one owner node at a time, under a lease.** Leases carry an epoch number that fences stale owners. There are never two owners of one object; that property is model-checked.
- Immutable and read-only replicas may be cached on any node.
- **Ownership moves by checkpoint-and-transfer.** The checkpoint is the migration format, so migration is a by-product of persistence rather than a separate subsystem that rots.
- There is no distributed shared memory across failure domains. LegoOS forbade writable shared memory across processors and still ran 1.34–1.68x slower than Linux with 25% of the working set local ([LegoOS summary](https://blog.acolyer.org/2018/10/22/legoos-a-disseminated-distributed-os-for-hardware-resource-disaggregation/)).
- There is no Sprite-style process migration with a home node forwarding location-dependent calls.

## Cluster metadata

- Cluster-global state — membership, naming roots, placement, leases, configuration — lives in a Raft-replicated log run by a user-level **metadata service.** That is where every production system keeps consensus (etcd for Kubernetes).
- **The data path never runs consensus.** It runs ownership and leases.
- Consensus is not in the kernel.

## Durability means a quorum

- Each node streams its checkpoint epochs ([persistence.md](persistence.md)) to a configured number of peers.
- Held output is released only when its epoch is durable on a quorum.
- When a lease expires, the metadata service reassigns ownership to a node that holds the latest quorum-durable epoch.

This generalizes Gray's transactions plus persistent process pairs into one mechanism ([Gray summary](https://people.eecs.berkeley.edu/~fox/summaries/dependable/gray_stop.html)). The epoch is the unit of crash consistency, replication, failover and migration at once.

## Topology

The hierarchy is core, chiplet, node, CXL pod, then Ethernet or RDMA cluster.

- **CXL pod:** 8–16 hosts, matching Azure Pond's finding that pools of that size capture most of the benefit, cutting DRAM cost by 7% within 1–5% of local performance ([Pond](https://arxiv.org/pdf/2203.00241)).
  - Pod shared memory carries message rings, read-mostly replicas and log buffers. **It never holds the only copy of mutable state.**
  - Pod memory is fenced by leases.
  - OSN enforces per-process isolation on pod memory itself, because CXL enforces only per-host permissions ([Space-Control](https://arxiv.org/html/2603.06951)).
- **Devices that are computers join as nodes**, not as devices behind a driver. A BlueField-4 DPU carries 64 Arm cores. FractOS showed that letting devices interact directly under capability-based security ran heterogeneous applications 47% faster ([FractOS](https://lsds.doc.ic.ac.uk/content/slashing-disaggregation-tax-heterogeneous-data-centers-fractos)).

## What OSN absorbs from the cluster layer above today's OSes

Kubernetes re-implements naming, identity and supervision above an OS that knows nothing about the cluster. OSN provides them natively:

- supervised, replicated component sets reconciled against a desired state held in the metadata log;
- label-style selectors as capability-filtered queries over a namespace;
- workload identity as a capability, not an IP address;
- configuration and secrets as capability-distributed objects.

Gray found administration caused 42% of outages, so fewer layers to operate is a reliability property, not polish.

## Verification

Cluster protocols are model-checked in TLA+ or P and run under deterministic simulation with node kills, partitions and disk errors before any proof. The Raft core is proved later, following the IronFleet pattern. See [assurance.md](assurance.md).

## Rejected alternatives

- **Single-system image with failure transparency.** It died every time it was tried on Linux, and it contradicts Waldo's argument.
- **Distributed shared memory across failure domains.** LegoOS's penalty, and the unsolved partial-failure problem of shared CXL memory.
- **Consensus in the kernel or on the data path.** Nothing in production does this, and it would put the hardest-to-prove protocol into the smallest trusted base.
