# Persistence: the checkpointed object store

## Model

**OSN is a memory-based operating system.** Memory is the primary abstraction: the OS and every object live in one memory world, and the disk is where that memory's pages are stored. There is no separate file world beside virtual memory, and no file API a program must use to make data durable. RAM holds the resident pages; NVMe holds every page, resident or not. This is a single-level store, the model IBM i has run commercially since the System/38 of 1978.

Two things are not left to ordinary paging, because ordinary paging gets them wrong:

- **Durability.** Writing dirty pages back one at a time does not make the system consistent: a crash between two write-backs leaves a mix of old and new pages that no program ever saw. OSN makes memory durable in whole, verified checkpoint epochs, plus explicit per-region commit. See Checkpoints and Commit.
- **Residency of hot data.** Pages move between RAM and disk by demand paging, but performance-critical code does not depend on synchronous faults. See Where pages live.

## Where pages live

- **Page storage:** NVMe, or virtio-blk inside a VM. Every page has its durable copy here.
- **Resident pages:** DRAM, with CXL-attached memory as a second tier where present.
- **Demand paging moves cold pages; the hot path does not wait on it.** Applications get asynchronous prefetch and pin calls, control over eviction in the style of vmcache ([vmcache, SIGMOD 2023](https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/_my_direct_uploads/vmcache.pdf)), and I/O errors as return values rather than signals.

Why the hot path is not left to the pager alone: on a fast NVMe array, Linux's OS-managed mmap ran 2–20x below direct I/O once eviction began, because of cross-core TLB shootdowns, a single eviction thread and page-table contention. It also gave unsafe transaction semantics, blocking faults and errors delivered as signals ([Crotty et al., CIDR 2022](https://db.cs.cmu.edu/papers/2022/cidr2022-p13-crotty.pdf)). Some of those costs come from Linux's shared-everything structure, which OSN's single-owner objects and per-core kernels avoid; how much of the gap that closes is a measurement listed in [open-questions.md](open-questions.md), not an assumption.

## Checkpoints

- The whole system's state is the capability tree plus the memory it covers, because the kernel has no heap ([kernel.md](kernel.md)).
- Checkpoints are incremental and copy-on-write, with a target period of about 10 ms on NVMe. Aurora reached that period on PCIe SSDs ([MemSnap, ASPLOS 2024](https://rcs.uwaterloo.ca/pubs/asplos24-memsnap.pdf)).
- Each checkpoint is a numbered **epoch**. The epoch is the unit of crash consistency, and in a cluster also of replication, failover and migration ([clustering.md](clustering.md)).
- **Every epoch passes an invariant checker before it is committed.** EROS learned that "once committed, an inconsistent checkpoint lives forever," checked invariants before every commit, and committed no bad image in seventeen years ([EROS, SOSP 1999](https://www.cs.yale.edu/flint/cs428/doc/eros.pdf)).
- **At least two committed generations are kept.** Rolling back to the previous generation is an operator action.
- The checkpoint service's commit path is proved ([assurance.md](assurance.md)).

## Commit

Applications that need transaction-level durability get a **per-region atomic persist call**: the named regions become durable together, immediately, without waiting for the next epoch. Databases need no write-ahead log of their own. MemSnap's per-transaction µCheckpoints gave SQLite 5x the throughput of its file APIs ([MemSnap](https://rcs.uwaterloo.ca/pubs/asplos24-memsnap.pdf)).

## Held output

- **Externally visible output is held until the epoch that produced it is durable.** That covers network packets, device writes and anything a user sees. TreeSLS calls this delayed external visibility ([TreeSLS](https://ipads.se.sjtu.edu.cn/projects/treesls.html)). In a cluster, durable means durable on a quorum ([clustering.md](clustering.md)).
- A channel that cannot tolerate the delay must be explicitly marked **unsynchronized**. Output sent on it may describe state that a crash rolls back; marking the channel makes that a visible decision, never a default.
- Input that arrives after the last durable epoch is lost on a crash. External peers retry, as they already must with any networked service.

The latency cost is real: one checkpoint period plus, in a cluster, a replication round trip on every externally visible action. That is right for durable services and wrong for a trading gateway, which is why unsynchronized channels and per-region commit are first-class, not afterthoughts.

## References

- **Object IDs are 128 bits** and are never reused while any on-disk reference to them exists.
- **Pointers are object-relative 64-bit references** — an index into a per-object table plus an offset — resolved through that table. Objects can move between hosts, memory tiers and storage without rewriting pointers. Twizzler measured this indirection at under 0.5 ns per operation ([Twizzler, ATC 2020](https://www.usenix.org/system/files/atc20-bittman.pdf)).

## Formats

The store's on-disk format is documented and versioned, and the store exposes a conventional file view for tooling and for the Linux domain. Closed storage formats are what a later retrospective blamed for orthogonal persistence's lack of adoption ([Dearle et al.](https://arxiv.org/abs/1006.3448)), and IBM i eventually had to add a conventional "teraspace" for POSIX code anyway ([i5toolkit](https://i5toolkit.sourceforge.net/notes/page_sls_tera.html)). The file view is a view onto the store, not a second store.

## Evolution

Evolution of persisted state is the problem no persistent system has solved; PJama's builders named it "a major barrier" ([Atkinson & Jordan](https://www.research.ed.ac.uk/en/publications/issues-raised-by-three-years-of-developing-pjama-an-orthogonally-/)). OSN designs it in from the start:

- Every persistent object carries a type and a schema version.
- Upgrading a program that owns persistent state requires an explicit migration function. An old layout is never silently reinterpreted.
- The migration function is verified, or at least differentially tested against the old reader.
- Executables ship with re-translatable IR ([objects.md](objects.md)), so a CPU change never strands stored programs.
- A schema upgrade is part of the first milestone ([bring-up.md](bring-up.md)), so the mechanism is proven before anything depends on it.

## Not depended on

**Byte-addressable persistent memory.** Optane loads took 305 ns against 81 ns for DRAM ([Izraelevitz et al.](https://arxiv.org/abs/1903.05714)); Intel wrote off $559M of Optane inventory, and the PMDK repository was archived in November 2025. Persistence over CXL relies on Global Persistent Flush plus batteries, with guarantees "much weaker than eADR's" ([arXiv 2504.17554](https://arxiv.org/html/2504.17554v1)). Battery-backed CXL memory may shorten the checkpoint path when present; the NVMe path must be correct without it.

## Rejected alternatives

- **Page write-back as the durability mechanism.** A single-level store whose only consistency rule is "dirty pages eventually reach disk" persists torn state. KeyKOS, EROS and PJama all needed checkpoints, journaling, output commit and evolution tools on top of paging.
- **A conventional file system as the primary store.** Files are a view onto the object store, not a separate durable world with its own consistency rules.
