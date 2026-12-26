# OSN — Operating System Next

OSN is an operating system designed and written entirely by AI. The AI that builds it also chooses its architecture.

It is a capability microkernel with memory-based persistence and clustering built into the object protocol. Its first role is **a self-healing substrate for durable, replicated services on small clusters of ordinary or confidential VMs**: the job that today takes Linux, Kubernetes, etcd and each database's own write-ahead log.

> **Status: design stage.** This repository contains the architecture and the research behind it. There is no kernel to build or boot yet. Everything below describes the design, not working software.

## Principles

In priority order. When two conflict, the higher one wins.

1. **Every change carries machine-checked evidence.** No human signs off the code, so a proof, a model-checked design or a replayable simulation seed takes the place of that sign-off.
2. **Clustering is native.** One message protocol runs from core to rack. The cluster hides where an object lives, and never hides that its owner failed.
3. **Memory is the primary abstraction.** The disk is where memory pages are stored, and there is no separate file world. Durability comes from verified checkpoints and explicit commit.
4. **Objects are capabilities to typed interfaces.** There is no ambient authority: the clock, randomness, network, storage and process creation each require a capability.

One shape runs through all of it: **small owners of state that interact only by message.** That keeps the kernel cheap to verify, the whole system deterministic to simulate, and the cluster able to survive a dead node.

## Architecture

| Area | Design |
|---|---|
| [Kernel](docs/kernel.md) | Capability microkernel in the seL4 lineage, targeting about 10,000 lines of Rust proved with Verus. No heap. One instance per core, with no shared writable state. |
| [Objects](docs/objects.md) | Versioned interfaces in a WIT-based IDL, reached through unforgeable handles. Failed components are restarted by a supervisor. Native applications are WebAssembly components. |
| [Persistence](docs/persistence.md) | The whole system is checkpointed in epochs, with a target period of about 10 ms. Output is held until the epoch that produced it is durable. |
| [Clustering](docs/clustering.md) | Each mutable object has one owner at a time, under a lease. Raft carries cluster metadata only. Durable means durable on a quorum. |
| [Platform](docs/platform.md) | x86-64 and AArch64 KVM guests first, with RISC-V in CI. Native virtio and NVMe drivers. Linux runs as a real kernel in its own domain, for compatibility and other drivers. |
| [Assurance](docs/assurance.md) | Frozen specifications, a mechanical acceptance gate that rejects proof escape hatches, and deterministic simulation of a multi-node cluster. |

## First milestone

Three QEMU/KVM virtual machines run one OSN cluster hosting a durable key-value service. Killing any one VM with `kill -9` loses no committed write, and the service resumes on the survivors. The milestone also includes a schema upgrade of the stored data.

The specifications, the acceptance gate and the simulator come before any kernel code. [docs/bring-up.md](docs/bring-up.md) gives the full order and the exit criterion for each step.

## Non-goals

- Re-implementing Linux.
- `fork`. Native code uses `spawn` with an explicit set of capabilities.
- Transparent process migration.
- Depending on byte-addressable persistent memory.
- Desktop and graphics in the first role.

## Documentation

Start with the [architecture overview](docs/overview.md). [Open questions](docs/open-questions.md) lists the riskiest assumptions, the tradeoffs accepted and what still has to be measured. The evidence behind the decisions is in the [research report](reports/AI%20designed%20operating%20system.md) and the [research notes](research_notes/AI%20designed%20operating%20system/).

## License

Copyright (C) 2026 Steve Shoecraft

OSN is source-available under the Apache License 2.0 with the Commons Clause; see [LICENSE](LICENSE). It is free for personal and commercial use. What you may not do is sell OSN itself.

**You can, for free:**

- use OSN for anything, including running a business on it;
- modify it, and keep your changes private;
- redistribute it free of charge, modified or not, under the license terms;
- build and sell your own applications that run on it;
- charge for consulting and support, under an [additional permission](ADDITIONAL-PERMISSIONS.md).

**You need a commercial license to:**

- sell OSN, under its own name or another;
- sell a hosted service or a product whose value comes entirely or substantially from OSN.

To ask about a commercial license, or whether your use needs one, open an issue on [GitHub](https://github.com/sshoecraft/osn/issues).

This is a summary. The license and the additional permission are the terms that apply.
