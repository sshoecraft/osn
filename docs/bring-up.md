# Bring-up order and the first milestone

This document defines what demonstrates the architecture and the dependency order that reaches it. It does not record progress; progress lives in `CHANGELOG.md` and the commit history.

## The first milestone

**Three QEMU/KVM virtual machines run one OSN cluster hosting a durable key-value service. Killing any one VM with `kill -9` loses no committed write, and the service resumes on the survivors from the last quorum-durable epoch. Every component on the path runs on the proved kernel and has survived thousands of simulated seeds of the same failure. The milestone includes a schema upgrade of the stored data.**

This milestone exercises all four principles in [overview.md](overview.md) at once, and it is OSN's first role: a self-healing substrate for durable replicated services.

## Order and acceptance

Each step's exit criterion is a machine-checkable artifact, and nothing is built before the harness that will judge it.

| Step | Build | Exit criterion |
|---|---|---|
| 0 | Specification repository: Verus kernel-object specs; TLA+ or P models of IPC and revocation, checkpoint commit, leases and membership. The acceptance gate. A deterministic simulator skeleton. CI on emulated x86-64, AArch64 and RISC-V. | The gate rejects a planted `assume` and an edited `ensures`. The simulator replays a byte-identical trace from a seed. |
| 1 | Uniprocessor kernel: Untyped and retype, CNodes with revocation, endpoints, notifications, scheduling contexts, address spaces, fault pools. | Verus proofs pass with zero escape hatches. Boots on QEMU x86-64 and AArch64. IPC call within about 2x of sel4bench on the same platform. |
| 2 | Root task; supervisor and restart; user-level virtio console, block and net drivers; the IDL compiler; the introspection protocol; the reserved hook for the Linux domain. | Any driver can be killed and restarted without a reboot, in simulation and on QEMU. |
| 3 | Checkpoint service over the capability tree; log on NVMe or virtio-blk; pre-commit invariant checker; two generations; per-region commit; held output. | Simulated power cuts at every I/O step produce zero inconsistent commits. Rollback to the previous generation works. |
| 4 | Per-core kernel instances and the monitor's replication protocol. | The model checker finds no violation. A throughput scaling curve on a 64-vCPU guest is recorded. |
| 5 | The same channel protocol across hosts; the Raft metadata service; ownership leases; quorum-durable epochs; failover. | Simulated three-node runs with node kills, partitions and disk errors lose no committed data and never produce two owners of one object. |
| 6 | The milestone on three real VMs, plus a schema upgrade of the stored data. | `kill -9` of a VM is survived end to end. The upgrade's migration function passes differential tests. |

## Why this order

- **The specifications, gate and simulator come before any kernel code.** In an AI-written project they are the only reviewer that never tires; anything built before them was never judged.
- **Persistence comes before the cluster** because quorum durability is built from checkpoint epochs.
- **The multikernel comes before the network** because the cross-core channel *is* the cross-host channel, and testing it on one node first is cheaper.
- **The schema upgrade is in the first milestone** because evolution is the problem every persistent system deferred until it was fatal.

## Immediately after the milestone

The Linux domain, NVMe and cloud NIC drivers, and the confidential-VM variant. Step 2 reserves the Linux hook so it is never bolted on.
