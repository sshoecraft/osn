# Assurance: how an AI-written OS earns trust

## The problem this solves

Generating plausible systems code is cheap; trusting it is not. Across 2025–2026 benchmarks, AI-written code that passes its functional tests is insecure most of the time. The best agent in Endor Labs' evaluation reached 84.4% functional correctness but 7.8% security correctness ([Endor Labs](https://www.endorlabs.com/learn/agent-security-league-evaluating-the-security-of-ai-coded-software)). On C/C++ memory-safety scenarios the best agent produced only 23.8% solutions that were both correct and secure ([SecureVibeBench](https://arxiv.org/pdf/2509.22097)).

Human projects answer this with human accountability; Linux requires a human `Signed-off-by` on every patch. OSN has no human author. **Its accountability object is the artifact that comes with each change: a proof, a model-checked design, or a replayable simulation seed.**

That is now affordable. On 849 proof tasks drawn from real verified Rust systems, an AI agent completed 81% overall and 83% on the Atmosphere kernel, and finished 23 of 25 proofs human experts had left incomplete ([VeruSAGE](https://arxiv.org/html/2512.18436v2)).

## What is trusted, in full

Everything not on this list is checked, not trusted.

1. **The specifications.** They are the only text whose correctness cannot be checked mechanically. See below.
2. **The proof checker** — Verus and its SMT solver — and **the acceptance gate.**
3. **The toolchain** — `rustc` and LLVM. A listed assumption until binary translation validation, as seL4 has, is affordable.
4. **Boot code and the hardware and DMA models.** Listed assumptions, reviewed adversarially.

## Evidence required, by kind of code

| Code | Evidence |
|---|---|
| Kernel; per-node monitor; checkpoint commit path | Verus proof against a frozen specification |
| Cluster protocols: replication, leases, membership, metadata log | TLA+ or P model checked first, deterministic simulation always; Verus proof of the Raft core later, following IronFleet |
| Everything else: drivers, services, libraries | Safe Rust, deterministic simulation, differential testing against a reference where one exists |
| `unsafe` | Only inside an allowlisted framework of named modules |

Cluster protocols are model-checked before they are proved because inductive invariants, the core of any distributed protocol, are where AI provers are weakest: 37% success on the Anvil cluster controller ([VeruSAGE](https://arxiv.org/html/2512.18436v2)).

## Specifications

- Specifications are Verus spec functions for verified code, plus TLA+ or P models for every protocol: IPC and revocation, monitor replication, checkpoint commit, leases and membership. AWS uses the same mix and adopted P because many engineers found TLA+ hard to learn ([Brooker & Desai, CACM 2025](https://cacm.acm.org/practice/systems-correctness-practices-at-amazon-web-services)).
- **Specifications are frozen with respect to implementation and proof work.** An agent writing code or proofs cannot change them.
- A specification changes only through a separate, logged path. Any agent may propose a change — VeruSAGE's agent found five real specification errors that experts confirmed — but no agent approves its own proposal, and the project owner is the final reviewer. Specification correctness is the top risk in this design (see [open-questions.md](open-questions.md)), and it is the one place where an independent check cannot be replaced by a machine.
- Specifications are executable and differentially tested: kernel-object specifications against seL4's published specification and behaviour, and any Linux-facing interface against Linux. Bugs found in verified systems have been in specifications, shims and tooling, not in proved code ([Fonseca et al., EuroSys 2017](https://dl.acm.org/doi/10.1145/3064176.3064183)).

## Roles

Implementation agents write code. Proof agents write proofs. Specification proposals come through their own path. The roles are separate so that no single agent both writes the code and decides what counts as correct for it.

## The acceptance gate

The gate is mechanical, lives outside any agent's write access, and admits a change only if all of these hold:

- Verus passes on every verified crate.
- Verified code contains no `assume`, `admit`, `external_body` or `axiom`.
- No `unsafe` appears outside the allowlisted framework modules.
- A diff against the base confirms that specification files and every `requires` and `ensures` clause are unchanged.
- The toolchain hash matches the pinned one, and the build is reproducible.
- The simulator passes the fixed regression seed set plus a batch of fresh random seeds.

Without a checker for these escape hatches, models inserted them on 7–14% of proof tasks; with one, every model fell below 1.5% ([VeruSAGE](https://arxiv.org/html/2512.18436v2)).

## Verified-code style

- Verified paths avoid procedural macros and `closed` spec abstractions. VeruSAGE identified both as where AI proof generation breaks down.
- The kernel's design choices — no heap, bounded system calls, a single event-driven stack, no shared mutable state between subsystems — are made for proof cost. Proof effort scales with proof size ([Staples et al.](https://www.trustworthy.systems/publications/nictaabstracts/Staples_JAMKK_14.abstract)), and a finite, loop-free system-call interface is what made push-button verification possible in Hyperkernel ([Hyperkernel](https://6826.csail.mit.edu/2019/papers/hyperkernel.pdf)). See [kernel.md](kernel.md).

## Deterministic simulation

- **All nondeterminism flows from one seeded source:** interrupts, device timing, scheduling, network delivery and partitions, disk errors, power loss, the clock and randomness. Time and randomness are capabilities in OSN ([objects.md](objects.md)), so the simulator can hand out its own.
- **The simulator hosts user-level components against a deterministic implementation of the kernel interface.** The kernel itself is covered by its proof, and its implementation of that interface is differentially tested against the simulator's. The kernel specification is the oracle for both.
- **Every test runs on a simulated multi-node cluster**, so the remote path is never the rarely exercised one ([clustering.md](clustering.md)).
- **Every failure becomes a (seed, commit) pair** that replays exactly, and every fix ships with that seed added to the regression set.

TigerBeetle reports that "one minute of VOPR time is equivalent to days of real-world testing" ([TigerBeetle VOPR](https://docs.tigerbeetle.com/about/vopr)); FoundationDB's simulator became the basis of Antithesis ([Antithesis](https://antithesis.com/docs/resources/deterministic_simulation_testing/)).

## Adversarial review

Review effort goes to the assumption list, not to proved code: boot, hardware and DMA models, the compiler, and whether the specifications say what is meant. seL4's own defect history shows bugs cluster in exactly those places ([seL4 proofs](https://sel4.systems/Verification/proofs.html)).

The checker, the gate and the toolchain are themselves attack surface. Poisoned-benchmark attacks on self-modifying coding agents have been demonstrated ([arXiv 2609.17817](https://arxiv.org/pdf/2609.17817)). Reproducible builds, pinned hashes and keeping the gate outside every agent's write access are the defence.
