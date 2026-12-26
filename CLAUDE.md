# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

OSN — Operating System Next. An operating system designed and written entirely by AI. Its architecture is chosen by the AI that builds it, not by a human. The design lives in `docs/`; start at `docs/overview.md`.

A capability microkernel in the seL4 lineage (about 10k lines, Rust proved with Verus, one instance per core), a memory-based single-level store (memory is the primary abstraction, the disk holds memory pages, durability comes from checkpoint epochs), and clustering built into the object protocol from core to rack. Priorities, in order: machine-checked evidence for every change; native clustering; memory-based persistence; objects as capabilities to typed interfaces. One shape throughout: small owners of state that interact only by message.

- GitHub: https://github.com/sshoecraft/osn (public)
- License: Apache 2.0 with the Commons Clause (`LICENSE`) — free to use, modify and redistribute; selling the software itself is not granted. Paid consulting and support are allowed by `ADDITIONAL-PERMISSIONS.md`.

## Architectural invariants

Breaking any of these breaks the design, not just the code. Each is explained in the doc named.

1. **The kernel has no heap.** Every kernel object is carved from user-supplied Untyped memory. Allocation stays out of every proof, and the capability tree plus the memory it covers is the whole checkpointable system state. (`docs/kernel.md`)
2. **Per-core kernel instances share no writable state.** Each instance is exactly the verified uniprocessor kernel; shared state would need a concurrent-kernel proof. (`docs/kernel.md`)
3. **Every system call is bounded.** Long operations are split into preemptible, restartable steps. Unbounded calls defeat both the proof and preemption. (`docs/kernel.md`)
4. **No ambient authority.** Clock, randomness, network, storage and spawn are capabilities. This is the security model, and it is what lets the simulator control all nondeterminism. (`docs/objects.md`)
5. **Externally visible output is released only after its epoch is durable** — on a quorum, in a cluster. Otherwise a crash rolls back state the outside world has already seen. (`docs/persistence.md`)
6. **Every mutable object has exactly one owner at a time, and shared memory never holds the only copy of mutable state.** Two owners, or state lost with a shared-memory failure, is unrecoverable. (`docs/clustering.md`)
7. **Failure is never hidden.** Every call can return "callee gone", and remote failure uses that same path. Clusters that hid failure rotted and died. (`docs/clustering.md`)
8. **Verified code contains no `assume`, `admit`, `external_body` or `axiom`, and specifications change only through the separate specification path.** Without that check, models inserted escape hatches on 7–14% of proof tasks. (`docs/assurance.md`)

## Build and test

No build system exists yet. Add the commands here when the first one lands.

## Routing Table

When working on a specific area, load the corresponding subsystem doc:

| Task / Area | Load This Doc |
|-------------|---------------|
| Design of any area: why it is shaped this way | `docs/overview.md`, then the area's doc in `docs/` |
| Cross-cutting / architecture | `.claude/awareness/structural-map.md` |
| Understanding who calls what | `.claude/awareness/structural-map.md` |

Each subsystem gets a row here and a doc at `.claude/awareness/subsystems/<name>.md`, written from `.claude/awareness/templates/subsystem.md.template`.

## [AWARENESS]

This project uses the three-layer awareness system.

- **Last updated**: 2026-10-19
- **Subsystem docs**: 0 of 0 subsystems documented
- **Structural map**: 2026-10-18, 0 tokens (0 source files)
- **Bootstrap version**: 1.0

Docs location: `.claude/awareness/`
Refresh map: `/project:refresh-map`
Full update: `/project:update-awareness`
