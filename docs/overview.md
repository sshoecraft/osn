# OSN architecture overview

OSN — Operating System Next — is an operating system designed and written by AI. Its architecture is chosen by the AI that builds it, not by a human. This directory is that design: what the system is, why it is shaped this way, what has been decided, and what is still open.

The evidence behind the decisions is in `reports/AI designed operating system.md`, with the underlying research notes in `research_notes/AI designed operating system/`.

## Principles, in priority order

1. **Every change carries machine-checked evidence.** No human writes or signs off the code. A proof, a model-checked design or a replayable simulation seed stands in for that sign-off. The architecture is chosen to make that evidence cheap to produce. See [assurance.md](assurance.md).
2. **Clustering is native.** A 2026 server socket holds 256–288 cores and already behaves like a small distributed system; a rack is a bigger one. OSN uses one message protocol from core to rack. It hides where an object lives and never hides that it failed. See [clustering.md](clustering.md).
3. **OSN is memory-based.** Memory is the primary abstraction, and the disk is where memory pages are stored; there is no separate file world. Durability comes from verified checkpoint epochs and explicit commit, not from page write-back. See [persistence.md](persistence.md).
4. **Objects are capabilities to typed interfaces.** There is no ambient authority. Object orientation lives in versioned interfaces reached through unforgeable handles, not in kernel class hierarchies. See [objects.md](objects.md).

When two principles conflict, the higher one wins. A feature that cannot be checked does not go into the kernel, however convenient it would be.

## One shape, used everywhere

Every part of the design converges on a single shape: **small owners of state that interact only by message.** That shape is what makes a kernel cheap to verify, a whole system deterministic to simulate, many cores scalable, and a cluster able to survive a dead node. Three consequences follow, and together they are the core of OSN:

- **The capability is the name.** Every resource, local or remote, is reached through a capability. There is no separate global naming scheme to keep consistent with the security model.
- **The checkpoint epoch is the unit of crash consistency, replication, failover and migration.** One mechanism, not four subsystems.
- **The message channel is the transport from core to rack.** Local is the degenerate case of remote, so the remote path is exercised on every call.

## Layers

| Layer | Decision | Document |
|---|---|---|
| Kernel | Capability microkernel in the seL4 lineage, about 10k lines, Rust proved with Verus, one instance per core | [kernel.md](kernel.md) |
| Authority | Object capabilities only; time, randomness, network and storage are capabilities | [objects.md](objects.md) |
| Object model | Typed, versioned interfaces in a WIT-based IDL; handles carry validated rights | [objects.md](objects.md) |
| Isolation | Hardware boundary between principals; language boundary within one; placement chosen at deployment | [objects.md](objects.md) |
| Persistence | Checkpointed object store: DRAM working set, NVMe home, verify before commit, per-transaction commit, output held until durable | [persistence.md](persistence.md) |
| References | 128-bit object IDs; object-relative 64-bit pointers | [persistence.md](persistence.md) |
| Distribution | Same channel protocol core to rack; one owner per mutable object under a lease; Raft log for cluster metadata only; durability means a quorum; failure always explicit | [clustering.md](clustering.md) |
| Applications | Native: Wasm components shipped with IR for re-translation. Legacy: a real Linux kernel in a domain | [objects.md](objects.md), [platform.md](platform.md) |
| Drivers | virtio and NVMe native in user space; everything else through a Linux driver domain | [platform.md](platform.md) |
| Hardware | x86-64 and AArch64 KVM guests first, confidential-VM ready; RISC-V RVA23 in CI; CHERI a future backend | [platform.md](platform.md) |
| Assurance | Frozen specs, AI-written code and proofs, mechanical acceptance gate, deterministic simulation | [assurance.md](assurance.md) |

## What OSN is for first

**A self-healing substrate for durable, replicated services on small clusters of ordinary or confidential VMs.**

Every new operating system since 2000 that reached real users had captive hardware or a captive market behind it — Fuchsia on Nest Hubs, HarmonyOS on Huawei phones. OSN has neither, so it has to win a narrow role where its design beats the incumbent stack outright. Durable replicated services are that role: today they need Linux plus Kubernetes plus etcd plus each database's own write-ahead log. In OSN a proved small kernel, quorum-durable checkpoints and built-in supervision replace those layers.

## Non-goals

- **Re-implementing Linux.** Linux runs in a box; see [platform.md](platform.md).
- **`fork`.** Native code uses `spawn` with an explicit capability set.
- **Transparent process migration.** Objects move by checkpoint-and-transfer; nothing forwards calls through a home node.
- **Byte-addressable persistent memory as a dependency.** It can accelerate the checkpoint path when present, never be required.
- **Desktop and graphics in the first role.** Driver cost alone rules them out until the Linux driver domain carries them.

## Documents

| Document | Covers |
|---|---|
| [assurance.md](assurance.md) | How an AI-written OS earns trust: specs, proofs, the acceptance gate, simulation |
| [kernel.md](kernel.md) | Kernel object model, execution model, paging, one kernel per core |
| [objects.md](objects.md) | Object layers, IDL, authority, failure model, introspection, isolation placement, application format |
| [persistence.md](persistence.md) | The checkpointed object store, commit, held output, references, evolution |
| [clustering.md](clustering.md) | Channel protocol, remote references, ownership, metadata, quorum durability, topology |
| [platform.md](platform.md) | Hardware targets, drivers, Linux compatibility |
| [bring-up.md](bring-up.md) | The first milestone and the dependency order that reaches it |
| [open-questions.md](open-questions.md) | Riskiest assumptions, accepted tradeoffs, what must be measured |
