# Kernel

## Shape

A capability microkernel in the seL4 lineage, written new in Rust and proved in Verus. Target size is about 10,000 lines. The kernel is small because proof effort scales with proof size, and because a small trusted base is the only kind an AI-written system can afford to trust.

seL4's published specification is used as a design reference and as a differential-testing oracle. Its code and proofs are never copied: they are GPLv2, which does not fit OSN's license, and OSN's kernel changes would void seL4's proofs anyway (see Rejected alternatives).

## Kernel object types

| Object | Purpose |
|---|---|
| Untyped | Raw physical memory. Every other kernel object is carved from Untyped by retype. |
| CNode | A table of capabilities. A derivation tree across CNodes records which capability was derived from which, so revocation can find every descendant. |
| TCB | A thread: register state, VSpace, CSpace root, bound scheduling context. |
| SchedContext | A CPU budget and period. A client can donate its SchedContext to a server for the duration of a call, so servers run on their callers' time. |
| Endpoint | Synchronous call/reply IPC rendezvous. |
| Notification | Asynchronous signal word, for interrupts and cross-core and cross-host wakeups. |
| VSpace and page-table objects | Address-space structure. |
| Frame | A mappable physical page or large page. |
| FaultPool | Frames and an address range delegated by the memory server, from which the kernel resolves anonymous page faults directly. See Paging. |
| IRQControl, IRQHandler | Authority to bind and acknowledge interrupts. |

Capabilities carry rights masks; rights only attenuate on derivation.

## What is not in the kernel

No heap. No file system. No namespace. No network stack. No drivers except the timer and the interrupt controller. No policy.

The absence of a heap matters twice. It removes allocation from every proof, and it makes the whole system state checkpointable: every kernel object lives in Untyped memory that user space handed to the kernel, so the capability tree plus the memory it covers *is* the system state. See [persistence.md](persistence.md).

## Execution model

- One kernel stack per core. The kernel is event-driven and mostly non-preemptible, with explicit preemption points.
- **Every system call is bounded.** Long operations — revoking a large derivation subtree, retyping a large Untyped, tearing down an address space — are split into preemptible, restartable steps.
- IPC uses endpoints, not thread IDs. Synchronous call/reply plus asynchronous notifications. Bulk data moves through shared memory. There is no kernel-mediated "long IPC" and there are no IPC timeouts. These are the choices two decades of L4 work kept ([Elphinstone & Heiser, SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)).
- The IPC fastpath is written in Rust, not assembly. The target is a cross-address-space call within about 2x of sel4bench on the same platform; sel4bench measures 413 cycles on Cortex-A57 and about 780 on x86-64 ([sel4.systems/performance](https://sel4.systems/performance.html)).

## Paging: policy-free fault pools

HongMeng, the only general-purpose microkernel with published data at phone scale, found that routing every page fault through capability checks on page tables made anonymous faults 3.4x slower than Linux ([HongMeng, OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)).

OSN adopts its fix from the start:

- The user-level memory server pre-allocates frames and pre-decides address ranges, and delegates them to the kernel as a FaultPool.
- On an anonymous fault inside a pooled range, the kernel maps a frame from the pool directly and records the mapping.
- The memory server reconciles the record asynchronously and refills the pool.

Policy stays in user space; the common fault never leaves the kernel. HongMeng cut fault latency by 72% and 33% on its two paths this way.

File-backed faults go to the store's pager. The pager, page cache and memory server form one trust domain from the start; see isolation placement in [objects.md](objects.md).

## Multicore: one kernel instance per core

**Each core runs its own instance of exactly the verified uniprocessor kernel. No writable state is shared between instances.**

- Cross-core interaction uses user-level shared-memory rings plus notification interrupts. That is the same channel protocol OSN uses between hosts ([clustering.md](clustering.md)).
- A per-node monitor, at user level, keeps capability and address-space replicas consistent across cores by message, as Barrelfish did ([Baumann et al., SOSP 2009](https://pdos.csail.mit.edu/6.828/2010/readings/barrelfish_sosp09.pdf)).

Why:

- The uniprocessor proof carries over unchanged; no concurrent-kernel proof is needed. No SMP configuration of seL4 is verified even today ([seL4 verified configurations](https://docs.sel4.systems/projects/sel4/verified-configurations.html)).
- A single big kernel lock does not scale at real system-call rates (HongMeng).
- 2026 sockets carry 256 Zen 6 cores (AMD Venice), 288 E-cores across 12 chiplets (Intel Clearwater Forest) and 192 Arm cores (Graviton5). A socket is already a distributed system.

The cost: message-based TLB shootdown was slower than inter-processor interrupts at small core counts in Barrelfish, though it scaled better. OSN accepts this because its native application model rarely spreads one address space across many cores. Legacy applications that do belong in the Linux domain ([platform.md](platform.md)).

**Fallback** if measurement says per-core instances lose: a clustered multikernel, with one instance per shared-cache cluster (CCX or chiplet) behind a big lock, as the L4 authors proposed ([SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)). The measurement is listed in [open-questions.md](open-questions.md).

## Checkpointability

Every kernel operation is atomic with respect to a checkpoint, and all kernel state resides in objects carved from Untyped. These are EROS's two design rules — "all state resides in pages and nodes" and "all kernel operations are atomic" ([EROS, SOSP 1999](https://www.cs.yale.edu/flint/cs428/doc/eros.pdf)) — and TreeSLS showed capability-tree checkpointing works on a modern microkernel ([TreeSLS](https://ipads.se.sjtu.edu.cn/projects/treesls.html)).

## Rejected alternatives

- **Using seL4 unmodified.** It would give proofs today, but per-core instances, checkpointable kernel state and fault pools would void them. Its x86-64 configuration has only C-level functional correctness, and its license does not fit OSN's.
- **A Rust framekernel such as Asterinas.** It gets Linux compatibility natively and is being verified in Verus ([Asterinas](https://arxiv.org/abs/2506.03876)), but its kernel services share one fault domain, and building around the Linux ABI pulls toward re-implementing Linux.
- **A monolithic or hybrid kernel.** A large trusted base written by an AI with no accountability is exactly the risk this design exists to avoid.
- **A kernel built as a class hierarchy.** Choices tried it; nothing ships it. Object orientation in OSN lives in interfaces, not in the kernel's implementation ([objects.md](objects.md)).
