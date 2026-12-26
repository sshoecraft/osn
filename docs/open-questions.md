# Open questions and accepted tradeoffs

## Riskiest assumptions

Ranked by how badly the design suffers if the assumption is false. Each has the earliest test that can falsify it.

| Rank | Assumption | Why it might be false | Earliest test |
|---|---|---|---|
| 1 | The specifications say what is meant | In an AI-written OS the specification is the only text whose correctness cannot be checked mechanically. No study measures how often reviewed kernel specs are proved but wrong, and bugs in verified systems sit in specs and shims ([Fonseca et al.](https://dl.acm.org/doi/10.1145/3064176.3064183)). | Executable specs differentially tested against seL4's behaviour and against Linux as an interface oracle; every agent-flagged spec issue tracked |
| 2 | AI provers cover the remaining proofs and keep up with code churn | Success on inductive invariants was 37% ([VeruSAGE](https://arxiv.org/html/2512.18436v2)). No published data on proof maintenance as code changes. | Proof-repair rate per kernel change, measured from the first kernel commits |
| 3 | Persistent state can be evolved across upgrades | Unsolved since PJama; no modern single-level store addresses it | A schema upgrade of a stateful service in the first milestone |
| 4 | Per-core kernels plus replication beat a shared kernel on 2026 sockets | Barrelfish's message-based TLB shootdown was slower at small core counts; no 2026 measurement exists | Scaling curve on a 64+ vCPU guest at bring-up step 4 |
| 5 | Holding output until it is durable is tolerable | Not quantified for modern interactive or networked workloads | p99 latency of a durable key-value service with and without held output |
| 6 | The checker, gate and toolchain are trustworthy | Poisoned-benchmark attacks on coding agents exist ([arXiv 2609.17817](https://arxiv.org/pdf/2609.17817)) | Reproducible builds, pinned hashes, gate code outside any agent's write access |
| 7 | Someone will run it | Every new OS since 2000 that reached users had captive hardware and distribution; OSN has neither | Win the narrow first role in [overview.md](overview.md) against Linux plus Kubernetes plus etcd |

## Tradeoffs accepted

- **Per-core kernel instances** trade shared-memory simplicity for verifiability and scaling. A multithreaded legacy application spanning many cores in one address space pays for message-based address-space replication; such applications belong in the Linux domain.
- **The microkernel structure** still pays on `fork`, page-cache coordination and `exec`. Native code gets `spawn`, never `fork`.
- **Held output** adds one checkpoint period plus a replication round trip to every externally visible action. Unsynchronized channels and per-region commit must be good, not afterthoughts.
- **Verification** slows feature velocity and pins OSN to verified configurations. seL4's proofs still lag its code by years.
- **Reusing Linux drivers** puts a large unverified component in the system. It sits in its own domain, restartable, holding only the authority its devices need.

## Not yet measured

These numbers decide details of the design and do not exist in the published record:

- The cost of a language-domain call, an address-space IPC and a protection-key domain switch on the same 2026 hardware with Spectre mitigations enabled. This fixes the isolation placement defaults in [objects.md](objects.md).
- The cost of Component Model calls at OS-service rates.
- Per-core kernel instances against a shared kernel on a 64+ vCPU guest.
- p99 latency with held output on a durable service.
- Proof-repair effort per kernel change.
- Checkpoint pause and write amplification at a 10 ms period on NVMe and virtio-blk.
- Fault and eviction cost on OSN's own pager under memory pressure, against the 2–20x mmap penalty measured on Linux. Single-owner objects and per-core kernels remove some of Linux's causes; how much is unknown.
