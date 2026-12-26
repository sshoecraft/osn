# Microkernel and Capability-Based OS Architectures: What Worked, What Failed, and Why (state as of October 2026)

Scope note: primary sources used where they could be retrieved. The full text of two papers was read directly: Elphinstone & Heiser, "From L3 to seL4: What Have We Learnt in 20 Years of L4 Microkernels?" (SOSP 2013), and Chen et al., "Microkernel Goes General: Performance and Compatibility in the HongMeng Production Microkernel" (OSDI 2024). Everything else comes from vendor or project pages, news, or Wikipedia, and is flagged where it matters. Items marked **[historical]** describe past state. Dates are given wherever the source gives them.

---

## 1. L4 family and seL4: how Liedtke overturned "microkernels are slow"; seL4's IPC cost, capability model, MCS, multicore, deployments, Foundation, LionsOS/Microkit/sDDF

### Takeaway
Liedtke showed in 1993 that Mach-era IPC slowness came from bad design, not from the microkernel idea. L4 IPC took about 5 µs on a 486-50, against about 100 µs (Mach: 114 µs) for contemporaries, a 10–20x improvement. Twenty years later seL4 IPC still costs a few hundred cycles, which is essentially unchanged in cycles across ISAs. seL4's lasting contribution is not speed. It is (a) a complete machine-checked proof and (b) a resource model with no kernel heap, in which all kernel memory is user-controlled "Untyped" capabilities that are retyped into objects. As of 2026 the open problems the L4 community itself named in 2013 are being closed one by one: time/scheduling (MCS proofs in 2026) and per-architecture security proofs (AArch64 confidentiality, Aug 2026). Verified multicore remains unsolved.

### Cited Findings

**Liedtke and the "microkernels are slow" verdict [historical]**
- By the early 1990s, typical one-way microkernel IPC cost was "around 100 µs", "too high for building performant systems". This produced "a trend to move core services back into the kernel" (Condict et al. 1994). Chen & Bershad (SOSP 1993) argued that high IPC cost was inherent to microkernel structure. — [Elphinstone & Heiser, SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- Liedtke [1993a] "demonstrated with his L4 kernel that microkernel IPC could be fast, a factor 10–20 faster than other contemporary microkernels". L3, its predecessor, also suffered IPC costs of order 100 µs and was commercially deployed in "a few thousand installations, mainly schools and legal practices". — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- Mach numbers on a 486DX-50: a UNIX syscall averaged 21 µs, while Mach IPC averaged 114 µs, "of which only 18 µs was hardware-related". Most of the cost was port-rights and validity checking inside the kernel. A no-op syscall took about 40 µs under BSD and "just under 500 µs" on a user-space Mach system. — [Wikipedia: Mach (kernel)](https://en.wikipedia.org/wiki/Mach_(kernel))
- L4 (V2) has "only seven system calls and uses 12k of memory", against about 140 functions and about 330 KB for Mach 3. L4 IPC on a 486DX-50 took "only 5 µs", which is faster than a UNIX syscall on the same machine and "over 20 times as fast as Mach". — [Wikipedia: Mach](https://en.wikipedia.org/wiki/Mach_(kernel)); [Wikipedia: L4 family](https://en.wikipedia.org/wiki/L4_microkernel_family)
- Para-virtualised Linux on L4 (L4Linux, Härtig et al. SOSP 1997) showed "only a few percent overhead" ([SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)). Wikipedia's figures are about 5–10% for L4 against 29% for co-located MkLinux on Mach ([Wikipedia: Mach](https://en.wikipedia.org/wiki/Mach_(kernel))).
- Liedtke's 1995 minimality principle: "A concept is tolerated inside the µ-kernel only if moving it outside the kernel, i.e. permitting competing implementations, would prevent the implementation of the system's required functionality." — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- One-way IPC cost across L4 generations (Table 1 of the SOSP 2013 paper):

  | Kernel | Year | CPU | MHz | Cycles | µs |
  |---|---|---|---|---|---|
  | Original L4 | 1993 | i486 | 50 | 250 | 5.00 |
  | Original L4 | 1997 | Pentium | 160 | 121 | 0.75 |
  | L4/MIPS | 1997 | R4700 | 100 | 86 | 0.86 |
  | L4/Alpha | 1997 | 21064 | 433 | 45 | 0.10 |
  | Hazelnut | 2002 | Pentium 4 | 1,400 | 2,000 | 1.38 |
  | Pistachio | 2005 | Itanium 2 | 1,500 | 36 | 0.02 |
  | OKL4 | 2007 | XScale 255 | 400 | 151 | 0.64 |
  | NOVA | 2010 | Core i7 Bloomfield (32-bit) | 2,660 | 288 | 0.11 |
  | seL4 | 2013 | Core i7 4770 Haswell (32-bit) | 3,400 | 301 | 0.09 |
  | seL4 | 2013 | ARM11 | 532 | 188 | 0.35 |
  | seL4 | 2013 | Cortex A9 | 1,000 | 316 | 0.32 |

  The authors conclude that IPC latency "has remained essentially unchanged in terms of clock cycles". They contrast this with Ousterhout's 1990 observation that OS performance was not scaling with CPU speed. Note the Pentium 4 outlier of 2,000 cycles, which shows how much context-switch-unfriendly microarchitecture matters. — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- Kernel size stayed flat: original L4 was 6.4 kSLOC of assembly; L4-embedded 9.0k; OKL4 3.0 15.0k; Fiasco.OC 37.6k; Pistachio 23.0k; seL4 (ARMv6) 10.2k. seL4 "compiles into about 9k ARM instructions". — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)

**L4 design decisions: verdicts after 20 years (SOSP 2013)**, all from [Elphinstone & Heiser, SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf):
- **Retained:** minimality as the key principle. **Retained:** user-level device drivers as a core feature. Only the timer driver and interrupt-controller driver stay in the kernel. IOMMUs enabled safe pass-through, and tagged TLBs cut context-switch costs on x86.
- **Replaced:** pure synchronous IPC. It is now synchronous IPC *augmented* with asynchronous notifications (seL4, NOVA, Fiasco.OC), or replaced by them entirely (OKL4). The reason: synchronous-only IPC "forces a multi-threaded design onto otherwise simple systems". On multicore, RPC "sequentialises client and server". The authors predicted async-only IPC "remains a possibility".
- **Replaced:** physical message registers by virtual message registers. In-register transfer gains have shrunk: 10% on ARM11 and 4% on Cortex-A9 for a 4-word message.
- **Abandoned:** long IPC (kernel-mediated bulk copy with in-kernel page faults). It was rarely used, added nested-exception complexity, and is not verifiable in C semantics. Shared buffers replaced it.
- **Replaced:** thread IDs as IPC destinations, by port-like *endpoints* (influenced by EROS). Thread IDs leaked server structure and created covert channels (Shapiro 2003). Unlike Mach ports, endpoints have no buffering.
- **Abandoned:** IPC timeouts. In practice only 0 and ∞ were ever used, so they were replaced by poll/block flags plus watchdogs.
- **Abandoned:** "clans and chiefs" IPC control. It was "probably the feature most cursed by people trying to build L4-based systems" and was replaced by capability-mediated access to endpoints.
- **Abandoned:** hierarchical process management and task-ID allocation.
- **Multiple approaches** on the recursive page-mapping model (mapping database). In L4-embedded, "25–50% of kernel memory use was consumed by the mapping database even without malicious processes". seL4 and OKL4 originate mappings from frame capabilities. NOVA and Fiasco.OC keep recursive mappings, and Fiasco.OC adds per-task kernel memory quotas.
- **Added:** user-level control of kernel memory (seL4 Untyped/retype), described as "seL4's main contribution to OS design".
- **Unresolved (2013):** principled policy-free control of CPU time ("the last major holdout of policy in the kernel"). Also unresolved: multicore in the age of verification.
- **Replaced:** per-thread kernel stacks (the process kernel) by an event-based single-stack kernel (seL4, OKL4, NOVA). An event kernel used a quarter of the per-thread memory and was 20% faster on AIM7. **Abandoned:** virtual TCB arrays.
- **Replaced:** lazy scheduling by "Benno scheduling", because lazy scheduling hurt WCET. **Replaced:** direct process switch, which is now subject to priorities.
- **Retained:** a mostly non-preemptible kernel with strategic preemption points.
- **Abandoned:** assembler for performance. seL4's C fastpath reached 188 cycles one-way on ARM11, "about 10% better than the fastest IPC we had measured on any other kernel on the same hardware". **Abandoned:** non-standard calling conventions and C++ (seL4, OKL4).
- **Replaced:** non-portability. Pistachio was 80–90% architecture-agnostic; seL4 is about 50% (x86 vs ARM), with virtual memory as the non-portable half.

**seL4 capability model (CNodes, Untyped, retype)**
- seL4 kernel object types are TCB, CNode (capability storage), synchronous Endpoint, asynchronous Endpoint (now "Notification"), Page Directory, Page Table, Frame, and Untyped. "The only operation possible on Untyped is to retype part of it into some object type." Derivations are recorded in a capability derivation tree. Retyping is the only way to create objects. Revoking an Untyped removes all caps to objects derived from it. — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- The resulting properties: all authority is explicit via capabilities; "the kernel itself for its own data structures adheres to the authority distributed to applications, including the consumption of physical memory"; each object can be reclaimed independently; all operations are bounded or preemptible. Property 3 "was crucial to formally proving the kernel's ability to ensure integrity, authority confinement and confidentiality". — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)

**seL4 current IPC cost (sel4bench, page generated Oct 2026)**, from [sel4.systems/performance](https://sel4.systems/performance.html). Cycles, mean (std dev), with fastpath:

  | Platform | IPC call | IPC reply | Notify | IRQ invoke | MCS call | MCS reply | MCS notify | MCS IRQ |
  |---|---|---|---|---|---|---|---|---|
  | Armv7-A Cortex-A9 i.MX6, 1.0 GHz | 368 | 353 | 1027 | 765 | 357 | 381 | 1363 | 1005 |
  | x86-64 Haswell i7-4770, 3.4 GHz | 778 | 648 | 1544 | 1724 | 794 | 671 | 1771 | 2016 |
  | x86-64 Skylake i7-6700 (no Meltdown mitigation) | 741 | 601 | 758 | 1661 | 768 | 666 | 1065 | 1944 |
  | Armv8-A Cortex-A57 (Jetson TX1), 1.9 GHz | 413 | 426 | 1057 | 885 | 428 | 444 | 1171 | 1008 |
  | RV64 SiFive U54 (HiFive U540), 1.5 GHz | 705 | 780 | 1175 | 983 | 748 | 802 | 3966 | 3591 |

  - "IPC call" means cycles to invoke a server in another address space on the same core. The client has the FPU enabled and the server does not. GCC 14.2.0, sel4bench-manifest commit 14040153.
  - The page claims seL4 "outperforms any microkernels by a factor of 2 to 10 times on key benchmarks" but cites no independent study. It admits "independent performance comparisons are scarce".
  - x86-64 IPC (~740–780 cycles) is about 2x the 2013 32-bit Haswell figure (301 cycles). This is plausibly due to 64-bit mode, FPU/Meltdown-era mitigations, and the measurement config, but the page does not explain it.
- HongMeng's OSDI 2024 paper measured an seL4 user-level pager round-trip of "about 140 ns on Pi4b measured using sel4bench", and noted that seL4 "does not support demand paging by default". — [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)

**MCS (mixed-criticality) scheduling extensions**
- MCS is a separate kernel configuration with its own benchmark row (above). Its IPC call/reply cost is within about 0–10% of the default. Notify and IRQ costs are higher, much higher on RISC-V (3966 vs 1175 cycles for notify). — [sel4.systems/performance](https://sel4.systems/performance.html)
- 29 Jun 2026: Proofcraft completed the functional-correctness proof for MCS seL4 on RISC-V. It will be ported to Arm 64-bit under DARPA's PROVERS program. — [seL4 News 2026](https://sel4.systems/news/2026.html)
- The verified-configurations page lists AARCH64_MCS and ARM_MCS proofs as "in progress" and RISCV64_MCS as an ongoing MCS configuration. — [docs.sel4.systems verified configurations](https://docs.sel4.systems/projects/sel4/verified-configurations.html)

**Verification status (2026)**
- Functional correctness proof completed 2009; translation validation removes the compiler from the TCB. Cost was about US$400 per line, against about US$1,000 for traditional high-assurance code (Heiser, 2015). Open-sourced 29 July 2014 (GPLv2 kernel/proofs, BSD libraries). 2019 ACM SIGOPS Hall of Fame; 2023 ACM Software System Award. — [Wikipedia: L4](https://en.wikipedia.org/wiki/L4_microkernel_family)
- Verified configurations by architecture:
  - **ARM (AArch32)**: functional correctness, integrity, confidentiality, binary correctness, and the capDL initialiser.
  - **ARM_HYP**: functional correctness only.
  - **AARCH64**: functional correctness, integrity, and confidentiality. FP and hypervisor are both enabled.
  - **RISCV64**: functional correctness, integrity, and confidentiality, with no fastpath.
  - **X64**: C-level functional correctness only.
  - **Unverified everywhere**: SMMU/IOMMU, debug interfaces, and kernel boot.
  - No SMP/multicore configuration is listed as verified.

  — [verified configurations](https://docs.sel4.systems/projects/sel4/verified-configurations.html)
- 24 Aug 2026: Proofcraft completed the AArch64 confidentiality proof, "complet[ing] the security-isolation proof for that architecture". — [seL4 News 2026](https://sel4.systems/news/2026.html)
- Releases: seL4 15.0.0 and Microkit 2.2.0 (31 Mar 2026); seL4 16.0.0 (breaking API changes) and Microkit 2.3.0 (breaking changes for x86_64) on 22 Jul 2026. — [seL4 News 2026](https://sel4.systems/news/2026.html)
- Heiser (Apr 2025) argues that proof-to-code ratios mislead, since proof size grows roughly with the square of spec size. Interactive theorem proving costs more than automated proving, but automated proving is limited to simpler specs. seL4's tight coupling makes modularising its proof hard. — [microkerneldude.org](https://microkerneldude.org/)

**Multicore**
- 2013 position: verification forces either a big kernel lock or a multikernel. "For a microkernel, where system calls are short, the [big lock] is not as silly as it may seem." A "clustered multikernel" (big lock per shared-L2 cluster, no memory migration between kernels) was proposed. Verdict: "Unresolved: Handling of multicore processors in the age of verification." — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- Neutrality's "Atoll" hypervisor is "planned as a multikernel configuration of seL4" for datacenter hardware with hundreds of cores (commercial R&D). Neutrality joined the seL4 Foundation on 13 Mar 2026. — [seL4 in use](https://sel4.systems/use.html); [seL4 News 2026](https://sel4.systems/news/2026.html)
- Counter-evidence from production: HongMeng found that "a big kernel lock is not scalable" on phones, at 61k syscalls/s plus long-running operations such as poll and energy-aware scheduling. — [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)

**Deployments**
- **[historical]** Qualcomm deployed NICTA's L4 (later OKL4) in modem chipsets from 2005. OKL4 shipments "exceeded 1.5 billion in early 2012". Apple's Secure Enclave (A7 onward) runs sepOS, based on NICTA's L4-embedded. — [Wikipedia: L4](https://en.wikipedia.org/wiki/L4_microkernel_family)
- **[historical]** Fiasco was the first L4 with significant commercial use (estimated shipments up to 100,000). PikeOS (Sysgo, an L4 V2 clone) is certified for avionics and deployed in aircraft and trains. — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- **DARPA HACMS (2012–2017)**: NICTA, Rockwell Collins, Galois, UMN, and Boeing built a high-assurance drone on seL4, with transfer to Boeing's AH-6 Unmanned Little Bird and a final demo in Sterling, VA in April 2017 ([Wikipedia: L4](https://en.wikipedia.org/wiki/L4_microkernel_family)). The red team could not compromise the in-flight helicopter's mission. At DEF CON 29 (2021) attackers failed to compromise the SMACCMcopter. — [seL4 in use](https://sel4.systems/use.html)
- **Automotive**: NIO mass-produces the ONVO L60 with the seL4-based SkyOS-M, announced at seL4 Summit 2024. NIO is a Premium Member of the Foundation. — [seL4 in use](https://sel4.systems/use.html)
- **Commercial products**: DornerWorks Secure Microkernel VM Composer; MEP SureVoice Solid (air-traffic and ship voice control, "24/7 availability"); Kry10 KOS. — [seL4 in use](https://sel4.systems/use.html)
- **Defence (2025 Summit, Prague, 3–5 Sep)**:
  - Collins Aerospace (RTX): seL4 in a Flight Vehicle Mission System.
  - DornerWorks and Collins: HAMR applied to "mission control software for UAVs".
  - MIT Lincoln Lab: NASA cFS ported to Magnetite on seL4.
  - German Cyberagentur (partly Ministry-of-Defence funded) keynote on formally verified IT.

  — [seL4 Summit 2025 abstracts](https://sel4.systems/Summit/2025/abstracts2025.html)

**seL4 Foundation**
- Created April 2020 under the Linux Foundation. — [Wikipedia: L4](https://en.wikipedia.org/wiki/L4_microkernel_family)
- New members in 2026:
  - Riverside Research (Associate, 19 Jan); it had acquired founding member Cog Systems.
  - Fraunhofer AISEC (Associate, 28 Jan).
  - Neutrality (13 Mar).
  - Gapfruit (1 Jun).
  - ANU (Associate, 18 Sep).

  seL4 Summit 2026 was held in Vancouver, 1–3 Sep, with a certification/compliance panel. — [seL4 News 2026](https://sel4.systems/news/2026.html); [Summit 2025 search results](https://sel4.systems/Summit/2025/program.html)

**LionsOS / seL4 Microkit / sDDF**
- LionsOS builds on the seL4 Microkit, a framework for statically architected OS personalities, and the seL4 Device Driver Framework (sDDF): driver interface specs, a driver template, control/data-plane implementations, and tools for high-performance I/O. — [Trustworthy Systems LionsOS](https://www.trustworthy.systems/projects/LionsOS)
- First release 0.1.0 on 2024-03-27, BSD-licensed. — [seL4 announce list](https://lists.sel4.systems/hyperkitty/list/announce@sel4.systems/thread/FKWRHF62WRCRRFZVIMJJDJVH6YMIVJP6/)
- Design principles (2025 Summit): fine-grained modularity, an event-driven model, strictly sequential code, use-case-specific policies, and a LionsOS verification agenda. — [TS slides, seL4 Summit 2025](https://sel4.systems/Summit/2025/slides/trustworthy-systems.pdf)
- Paper: Heiser et al., "Fast, Secure, Adaptable: LionsOS Design, Implementation and Performance" (arXiv 2501.06234, Jan 2025, rev. May 2025). It claims "excellent performance on system-call intensive workloads". — [arXiv](https://arxiv.org/abs/2501.06234). A secondary summary reports LionsOS beating Linux on networking, with higher throughput, lower CPU use, and 3–10x lower latency. — [alphaxiv overview](https://alphaxiv.org/overview/2501.06234v2) (not verified against the paper's tables)
- 2024: Microkit work was mostly hypervisor/VM support; RISC-V was merged and x86 was in progress. — [LionsOS Summit 2024 slides](https://www.sel4.systems/Summit/2024/slides/lions-os.pdf). By Jul 2026 Microkit 2.3.0 shipped "breaking changes for x86_64", which implies x86_64 support now exists. — [seL4 News 2026](https://sel4.systems/news/2026.html)
- Time protection: Heiser argues that partitioning shared microarchitectural state (e.g., cache colouring), plus a hardware reset mechanism for non-partitionable state (the proposed `fence.t`), would defeat GoFetch-class attacks (Apr 2024). — [microkerneldude.org](https://microkerneldude.org/)

### Inferences
- The "microkernels are slow" verdict was a verdict on Mach's implementation: heavy port-rights checking, a large cache footprint, and user-level pagers on every fault. It was not a verdict on the structure. Since the mid-1990s, the cost of a single protected IPC has been bounded by hardware mode-switch and address-space-switch cost, not kernel software. The design target for a new kernel is "a few hundred cycles per IPC round-trip on modern cores".
- seL4's verdicts are now de facto best practice for a new capability microkernel:
  - endpoints, not thread IDs;
  - synchronous call/reply plus async notifications;
  - no long IPC;
  - no IPC timeouts;
  - an event-based single-stack kernel;
  - explicit kernel memory via Untyped/retype;
  - user-level drivers;
  - C, or a verifiable language, with no assembly fastpaths.
- **Background knowledge, not re-verified in this session:** MCS replaces "time slices" with scheduling-context capabilities (budget/period) that can be donated over IPC to "passive servers" (Lyons et al., EuroSys 2018). This is how seL4 answers the 2013 "time is unresolved" verdict. The 2026 RISC-V MCS proof suggests it is now the long-term configuration.
- Multicore + verification is still the weakest point of the seL4 approach. Production general-purpose systems (HongMeng) abandoned the big lock. Verified seL4 is effectively single-core per kernel instance, with multikernel configurations proposed for scale.

### Gaps
- No independent, third-party, apples-to-apples IPC comparison (seL4 vs Fiasco.OC vs Zircon vs QNX) was found for 2024–2026. seL4's "2–10x faster" claim is self-reported.
- Exact LionsOS benchmark tables (throughput, CPU %, latency) were not read from the paper itself.
- The state of the seL4 SMP configuration (unverified, big-lock) and of any multicore verification roadmap was not confirmed from a primary 2026 source.
- Current Foundation membership totals and the full list of Premium members were not retrieved.

---

## 2. QNX, Minix 3, Fuchsia/Zircon, Redox, Genode, HarmonyOS NEXT / HongMeng: architecture, deployment, what each got right or wrong

### Takeaway
The microkernels with real volume are embedded or appliance OSes with a narrow ABI: QNX in 275M+ cars, OKL4 in billions of modems, Minix 3 inside Intel's ME, and seL4 in defence and a mass-produced car. The only general-purpose microkernel at phone scale with published data is Huawei's HongMeng, "tens of millions" of devices as of 2024. It got there by keeping the microkernel structure while dropping microkernel orthodoxy where it cost performance:
- trusted services moved into kernel space behind hardware domains;
- tightly coupled services coalesced;
- capabilities supplemented with mapped "address tokens";
- anonymous paging done in the kernel;
- full Linux ABI plus reuse of 700+ unmodified Linux drivers.

Fuchsia/Zircon shipped on Nest Hubs but lost its general-purpose ambitions after the 2023 cuts. Redox and Genode remain small, technically interesting, and undeployed at scale.

### Cited Findings

**QNX**
- QNX software is embedded in "more than 275 million vehicles" (Counterpoint, Dec 2025), up 100M since 2020. — [QNX press release via ACCESS Newswire](https://www.accessnewswire.com/newsroom/en/electronics-and-engineering/qnx-embedded-technology-now-powering-more-than-275-million-vehicles-on-1117036)
- The FY2025 10-K gives >255M vehicles (+20M YoY) and "16 of the top 20 global OEMs" for cockpit. — [BlackBerry 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1070235/000107023525000068/bbry-20250228.htm)
- QNX "once supported tablets/phones and ran AOSP apps via virtual machine". It "discontinued this due to limited compatibility and performance" and "has fully transitioned to embedded markets". — [HongMeng OSDI 2024, footnote 1](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)

**Minix 3**
- Drivers run as separate user-mode processes. A "reincarnation server" pings drivers and replaces dead or hung ones with fresh copies. The goal was a "reliable, self-healing, multiserver Unix clone". Kernel calls by drivers add "about 500 ns". Kernel figures are inconsistent across sources (about 4,000–6,000 lines). — [Wikipedia: Minix 3](https://en.wikipedia.org/wiki/Minix_3)
- Minix 3 is the OS of Intel's Management Engine from ME 11 (Skylake/Kaby Lake). The last release was 3.3.0 (Sept 2014), with 3.4.0rc6 in May 2017. The project has been dormant since late 2018, and the infobox says "Discontinued". — [Wikipedia: Minix 3](https://en.wikipedia.org/wiki/Minix_3)

**Fuchsia / Zircon**
- Zircon is an object-capability kernel derived from Little Kernel (LK), mostly C++. It is event-driven, has no Unix signals, and represents resources as objects rather than files. — [Wikipedia: Fuchsia](https://en.wikipedia.org/wiki/Fuchsia_(operating_system))
- Shipped to consumers on the first-gen Nest Hub on 25 May 2021 (all units by Aug 2021), with "no user-facing changes". Second-gen Nest Hub rollout began May 2023. In January 2023, Google layoffs hit 16% of Fuchsia employees. Latest release listed is F31 (22 Jul 2026). — [Wikipedia: Fuchsia](https://en.wikipedia.org/wiki/Fuchsia_(operating_system)); [HN discussion of 2023 layoffs](https://news.ycombinator.com/item?id=34515277)
- Starnix is a "runner" that lets "unmodified Linux programs run on a Fuchsia system". It is a user-space program that translates Linux syscalls into calls to Fuchsia subsystems, with Starnix containers and its own VFS. The docs page was last updated 2026-01-22, so it is still maintained. — [fuchsia.dev Starnix](https://fuchsia.dev/fuchsia-src/concepts/starnix)
- "microfuchsia": a project to boot Fuchsia on existing (Android) devices via virtualization, possibly as an alternative to microdroid. Its current status was not found. — [Android Police](https://www.androidpolice.com/google-bring-fuchsia-to-android/)
- Commentary pieces judge the general-purpose vision over. PCWorld: "future … doesn't look rosy". These are opinion, not official statements. — [PCWorld](https://www.pcworld.com/article/1482845/the-future-of-googles-fuchsia-os-doesnt-look-rosy.html)
- CVE-2025-36940 (published Aug 2026): a use-after-free in Zircon's pager proxy allowing local privilege escalation, CVSS 8.8. — [SentinelOne CVE DB](https://www.sentinelone.com/vulnerability-database/cve-2025-36940/)
- HongMeng's authors state that Zircon (like seL4 and Fiasco) does not support `fork`. Zircon "cannot run on Pi4b and is several times slower" in IPC (citing prior work). — [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)

**Redox**
- Rust microkernel OS created by Jeremy Soller (System76), first published 20 April 2015. Components: RedoxFS (ZFS-inspired), relibc, Orbital, and the Ion shell. Latest tagged release is preview 0.9.0 (9 Sep 2024). "Not yet stable." — [Wikipedia: Redox](https://en.wikipedia.org/wiki/Redox_(operating_system))
- The April 2026 status report covers real-hardware boot improvements, an updated ACPI crate, and reduced boot time on multi-core. — [Phoronix, May 2026](https://phoronix.com/news/redox-os-april-2026)

**Genode**
- A component framework in which each program runs in its own sandbox with only the access rights and resources it needs. Sub-sandboxes are hierarchical, and communication goes only over defined channels. It runs on NOVA, seL4, Fiasco.OC, its own custom kernel, and Linux (for development). The Sculpt OS desktop distribution uses NOVA. AGPL-3.0 with commercial licensing. — [Wikipedia: Genode](https://en.wikipedia.org/wiki/Genode)
- Sculpt OS 26.04 (30 Apr 2026) exposes the system configuration data model directly to the user, and Linux-based drivers moved to kernel 6.18. Genode 26.05 (29 May 2026) turned Sculpt features into reusable framework components, added Qt 6.8.3, and completed the move from GitHub to Codeberg. — [Genode news](https://genode.org/news/sculpt-os-release-26.04); [Genode 26.05](https://genode.org/news/genode-os-framework-release-26.05); [Phoronix](https://phoronix.com/news/genode-os-26.05-released)

**HongMeng (HarmonyOS NEXT kernel): OSDI 2024 paper findings**, all from [Chen et al., OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf) / [USENIX page](https://www.usenix.org/conference/osdi24/presentation/chen-haibo) unless noted:
- **Deployment and certification**: "tens of millions of devices" (routers, vehicles, smartphones); project >7 years old as of 2024. Certified ASIL-D (safety) and CC EAL6+ (security). Critical components are "semi-formally verified".
- **Size**: core kernel 90k LoC in "a confined subset of C" (scheduler, serial/timer drivers, access control). OS services total over 1M LoC.
- **Observation 1 (IPC frequency)**: average IPC rate is 41k/s on phones, 7k/s in vehicles, and 0.6k/s in routers ("70x higher in smartphones than routers"). Syscalls run at 61k/s on phones (13x routers). Memory-mapped-file page faults run at 5k/s, and each costs an extra memory-manager↔FS round-trip.
- **Observation 2 (state double bookkeeping)**: in the multi-server design, page-cache misses are "2x slower than Linux", 16% of app-startup time. Double page caches cost an extra 50 MB on top of 120 MB.
- **Observation 3 (capabilities inhibit cooperation)**: capabilities that "hide kernel objects" made anonymous page faults "3.4x slower than Linux" (27k/s on phones, 80% of minor faults).
- **Observation 4 (POSIX subset is not enough)**: binary Linux ABI is mandatory because apps ship as binaries. `poll`, `ioctl`, and `fork` are hard without central state.
- **Observation 5 (drivers)**: routers need <20 drivers; vehicles and phones need >700. Rewriting them was estimated at ">5,000 person-years".
- **IPC design**: synchronous RPC-like thread migration (switch only stack and instruction pointer, bypass the scheduler). Privilege/address-space switching and cache/TLB pollution still account for "50% of total IPC cost".
  - Pre-bound stacks plus an adaptive pool.
  - A reserved stack pool for OOM reclaim.
  - Per-root-caller accounting of time, energy, and memory.
- **Differentiated isolation classes**:
  - IC0: no isolation, function calls. Only the ABI shim runs here.
  - IC1: kernel-space services isolated by Intel PKS or ARM watchpoints, plus CFI via ARM pointer authentication, binary scanning, and a secure monitor. Limits are 16 domains on PKS and 4 on watchpoints. IC1 halves IPC latency compared with IC2↔IC2.
  - IC2: classic address-space isolation, "slightly slower than seL4" because of fine-grained locking for multicore.
- **Flexible composition / coalescing (FS + memory manager on phones)**: page-fault cost drops from 7,092 cycles (separate) to 5,290 (coalesced) to 3,785 (shared page cache), against Linux at 3,432. tmpfs write rises from 1,492 to 2,133 MB/s, against Linux at 2,067. Memory footprint falls from 190 to 120 MB, a 37% reduction.
- **Address tokens**: a kernel object sits on its own page and is granted by mapping it, read-only or read-write. RW objects are updated directly; RO objects are updated via a checked `writev` syscall. This loses fine-grained operation restriction and chain revocation compared with capabilities. Only selected co-managed objects use it (page table, VSpace, PCache, OPLog, poll list).
- **Policy-free kernel paging**: the memory manager pre-decides address ranges and pre-allocates pages. The kernel maps anonymous faults directly and logs them. Read/write fault latency drops 72%/33% on Pi4b and 75%/55% on a Kirin9000 little core, "slightly shorter than Linux".
- **Linux ABI**: an IC0 shim redirects syscalls to IPCs and holds the central fd table, which enables `poll` and `fork`. It passes AOSP CTS/VTS. Hyrum's Law bites: one app depended on a specific epoll return order.
- **Driver container**: the Linux kernel is reused as a userspace runtime for unmodified drivers (700+ reused; LTS 4.4, 4.19, 5.10 supported; the 4.19→5.10 upgrade took <100 changes). Hot drivers such as UFS use a "twin driver", a native data-plane driver in IC1, which gives 140% higher throughput at 4K than without the split and matches Linux.
- **LMbench vs optimised Linux 5.10 on Kirin9000**:

  | Benchmark | Linux | HongMeng |
  |---|---|---|
  | lat_ctx | 4.53 µs | 3.41 µs (32% faster) |
  | bw_tcp | 1,812 MB/s | 3,109 MB/s |
  | lat_proc fork | 323 µs | 1,280 µs (4x slower) |
  | exec | 336 µs | 1,305 µs |
  | thread create | 28.6 µs | 54.3 µs |

  Real-app fork overhead was reduced from 150 ms to 60 ms (Linux: 30 ms).
- **End-to-end results**:
  - Phones: app cold start 17% shorter (geomean over top 30 AOSP apps); 19% fewer executed instructions; 10% fewer frame drops; audio interrupt latency down 65%.
  - Routers: 30% less memory, 30% more connections.
  - Vehicles: cold boot 1.5 s → 0.6 s; cross-domain latency 250 µs → 100 µs.
- **Lessons stated by the authors**:
  - "Compatible first, then nativize gradually."
  - "Specification alone is insufficient": test compatibility at scale.
  - "Deploy first, then optimize continuously."
  - "Complete formal verification using interactive theorem proving is unsustainable due to the rapid growth in code size", so they use automated and semi-formal methods.
  - Rare hardware faults are amplified at scale.
  - "Big kernel lock is not scalable" on phones.
- **Hybrid-kernel critique**: NT and XNU "combine a core microkernel … with all other services as a whole in the kernel space". Their "OS services … are not least privileged and not well isolated."
- **HarmonyOS install base (secondary sources)**: >66M HarmonyOS 6 devices (June 2026); >80M (20 Aug 2026); "HarmonyOS 6 and 7" >85M (Sep 2026). — [HuaweiCentral](https://www.huaweicentral.com/harmonyos-6-reached-66-million-devices/amp/); [Mobilissimo](https://www.mobilissimo.ro/stiri-diverse/harmonyos-trece-de-85-de-milioane-de-dispozitive-si-se-apropie-rapid-de-pragul-de-100-de-milioane). These are HarmonyOS (NEXT-lineage) consumer counts. They are not official Huawei filings and not explicitly HongMeng-kernel counts.

### Inferences
- **What each got right or wrong:**
  - **QNX** got the embedded RTOS niche right (message passing, POSIX, certification) and lost the phone/tablet market on compatibility and performance.
  - **Minix 3** got self-healing driver restart right but never built an ecosystem. Its largest deployment (Intel ME) is invisible and single-purpose.
  - **Fuchsia** got capability handles and a component model right, and invested in a Linux-compatibility runner (Starnix). It shipped only where the whole device stack was Google-controlled (Nest Hub). Without a compelling migration path for Android/ChromeOS it lost priority after 2023.
  - **HongMeng** is the existence proof that a multi-server microkernel can beat tuned Linux on a phone. It did so by making isolation a deployment-time configuration knob rather than a design-time absolute, and by obsessively matching Linux's binary ABI and driver base.
  - **Redox and Genode** show that clean designs (Rust, recursive resource trading) are achievable by small teams, but neither has the driver or app compatibility to deploy at scale.
- For a new OS, the HongMeng data suggests the main performance risk after IPC is solved is the *number* of boundary crossings: per-syscall fan-out, double-kept state, and fault round-trips. Cost per crossing matters less. Design for coalescable services and for in-kernel "policy-free mechanisms with user-precomputed policy" from the start.

### Gaps
- No primary 2025–2026 Google statement on Fuchsia staffing, Starnix production use, or microfuchsia status was found. Device counts for Fuchsia (Nest Hubs) are unknown.
- No independent benchmark of HongMeng was found; all numbers are Huawei's.
- QNX architectural details (QNX 8.0 SDP, multicore scheduler changes) were not researched in this pass.
- GNU Hurd's 2025–2026 status (e.g., Debian GNU/Hurd releases) was not retrieved.
- Redox kernel size, the scheme/URL namespace design, and funding sources were not confirmed from the sources fetched.

---

## 3. Mach and the failure modes: why Mach 3 / Hurd / NT / XNU went hybrid; what specifically costs performance; mitigations

### Takeaway
Mach 3 was slow because of its *implementation*:
- expensive in-kernel port-rights and validity checking;
- a large kernel (~330 KB);
- a big cache footprint at a time when CPU speed grew about 60%/yr and memory speed about 7%/yr;
- a generic external-pager design that added IPC round-trips on page faults.

The industry's response was co-location: the Unix server was pulled back into kernel space (OSF/1, MkLinux, NeXTSTEP → XNU), which kept the Mach interfaces but dropped the isolation. Today's costs are well understood: mode switch, address-space switch and TLB/cache pollution (about half of IPC cost per HongMeng), copying, and above all crossing *frequency*. Each has known mitigations.

### Cited Findings
- **Mach 3 performance [historical]**:
  - Mach 2.x was "perhaps as much as 25%" slower than monolithic kernels.
  - Mach 3 vs Ultrix on MIPS R3000 showed "a performance hit as great as 67% on some workloads".
  - 1997-hardware benchmarks found Mach 3.0 Unix single-server implementations "about 50% slower than native UNIX".
  - A system-time call through a user-space server needed "four context switches and memory mappings, plus two message verifications".
  - CPU performance grew about 60%/yr against about 7%/yr for memory access, so cache misses dominated IPC.
  - "A one-size-fits-all pager and expensive IPC to reach user-space pagers" cancelled out the benefits.

  — [Wikipedia: Mach (kernel)](https://en.wikipedia.org/wiki/Mach_(kernel))
- **Co-location**: "Developers kept a single large OS server but let it run in user space during development and in kernel space for speed". Examples are Lites, MkLinux, OSF/1, and NeXTSTEP/macOS; Chorus built this in, and Mach 4 added co-location primitives. In XNU, file systems, networking, process and memory management run in-kernel, "most calls use ordinary system calls rather than message passing". — [Wikipedia: Mach](https://en.wikipedia.org/wiki/Mach_(kernel))
- The early-90s trend was "to move core services back into the kernel" (Condict et al., OSF RI 1994). Chen & Bershad (1993) argued high IPC costs were "an inherent consequence of the structure". L4 refuted this with a 10–20x improvement. — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- Liedtke noted ports (vs direct thread IDs) could be implemented with "an overhead of 12% (mostly 2 extra TLB misses)". Large pages later reduced this indirection cost. — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- "In the x86 world, [user-level drivers] have profited from dramatically decreased context-switching costs enabled by TLB tagging." — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- The Pentium 4 cost 2,000 cycles for an L4 IPC against 36 on Itanium 2, showing that microarchitecture (pipeline flush on mode switch) can dominate. — [SOSP 2013 Table 1](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- **Modern breakdown**: even with thread-migration IPC that skips scheduling and register switching, "privilege level/address space switching and cache/TLB pollution … accounts for 50% of total IPC cost". — [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)
- **Mitigations in production** (HongMeng):
  - intra-kernel isolation via Intel PKS or ARM watchpoints instead of address spaces, which halves IPC latency;
  - service coalescing;
  - shared mapped kernel objects;
  - policy-free in-kernel fault handling;
  - shared-memory data planes for drivers.

  [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf) also cites hardware proposals such as XPC (ISCA 2019, "architectural support for secure and efficient cross process call").
- **Bulk data**: long IPC copy was abandoned. "Shared buffers can avoid any explicit copying between address spaces, and are generally preferred for bulk data transfer"; asynchronous interfaces give batching. — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- **Windows NT / XNU** are classified as hybrid kernels whose services run "as a whole in the kernel space (Executive in NT and BSD in XNU)", so they "do not inherit many advantages of microkernels". — [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)
- **Meltdown mitigations** visibly affect IPC cost. sel4bench reports its Skylake numbers "without Meltdown mitigation" as a separate case. — [sel4.systems/performance](https://sel4.systems/performance.html)

### Inferences
- **The cost hierarchy for a modern microkernel, most to least important:**
  1. Number of crossings per user-visible operation. This is architectural: service decomposition, central versus distributed state, fault paths.
  2. Address-space switch and TLB/cache pollution, mitigated by ASID/PCID tagging, large pages, and domain-based isolation (PKS/MPK/POE/CHERI) where address spaces are not needed.
  3. Mode-switch cost, which depends on hardware and on Spectre/Meltdown mitigations.
  4. Copy overhead, solved by shared memory and zero-copy rings.
  5. Kernel IPC path length, which is solved: a few hundred cycles.
- **Background knowledge, not re-verified in this session:** NT 4.0 (1996) moved the window manager and GDI from the user-mode CSRSS server into the kernel (win32k.sys) for performance. That is the NT analogue of Mach co-location. A source should be found before this is quoted.

### Gaps
- Primary-source figures for NT 3.x vs NT 4.0 GDI performance, and for GNU Hurd performance and status, were not retrieved.
- No current (2024–2026) measurement of TLB-flush cost with and without PCID on modern x86/Arm cores was collected.

---

## 4. Capability systems (KeyKOS, EROS, CapROS, Coyotos): design, why they never went mainstream; object-capability vs ACL; ambient authority in POSIX

### Takeaway
The "pure" capability OS lineage (GNOSIS → KeyKOS → EROS → CapROS/Coyotos) proved several key ideas: orthogonal persistence, formally verified confinement, and IPC performance competitive with L4. It never went mainstream. Key Logic collapsed (1991), EROS was "purely a research system and never deployed", and Coyotos stopped around 2009, partly over security issues found in synchronous IPC designs. The ideas survived by absorption rather than as whole systems:
- endpoints instead of thread IDs in seL4 and Fiasco.OC (explicitly "influenced by EROS");
- capability handles in Zircon;
- Capsicum, WASI and CHERI.

### Cited Findings
- **KeyKOS** began in the mid-1970s at Tymshare as GNOSIS. McDonnell Douglas bought Tymshare in 1984 and spun off Key Logic in 1985, which renamed it KeyKOS. It was a "persistent, pure capability-based operating system" for IBM S/370, nanokernel-based, able to emulate VM, MVS, and POSIX. Authors: Norm Hardy, Bill Frantz, Charlie Landau. Final release 1988. Predecessor of EROS; successors CapROS and Coyotos. — [Wikipedia: KeyKOS](https://en.wikipedia.org/wiki/KeyKOS)
- **EROS**:
  - Begun in 1991 as a clean-room reconstruction after Key Logic's collapse.
  - By 1999 a Pentium implementation "was performance-competitive with the L4 microkernel family", and its confinement mechanism had been formally verified.
  - Capabilities are the sole way to name and use resources.
  - Automatic data and process persistence.
  - "In 2003, serious security issues were found in synchronous IPC designs, which affect EROS and L4", and EROS work halted in favour of Coyotos.
  - EROS "was purely a research system and was never deployed"; final release 2005.
  - Coyotos work stopped around 2009, "unlikely to resume". CapROS continues as an open-source, commercially oriented successor.

  — [Wikipedia: EROS](https://en.wikipedia.org/wiki/Extremely_Reliable_Operating_System)
- "By late 1992 … microkernel IPC faced performance problems, and the 386 and 486 had costly user/supervisor transitions", which made component-structured systems uncertain. — [Wikipedia: EROS](https://en.wikipedia.org/wiki/Extremely_Reliable_Operating_System)
- **Confinement** "has been formally verified for pure capability systems. Safety is decidable for them, while the general case is undecidable (HRU)." — [Wikipedia: EROS](https://en.wikipedia.org/wiki/Extremely_Reliable_Operating_System)
- **Influence on L4**: "The influence of EROS [Shapiro et al., 1999] and increasing security focus resulted in a move to capabilities … first with the 2.1 release of OKL4 (2008) and soon followed by Fiasco (renamed Fiasco.OC)". IPC endpoints were "influenced by EROS". Global thread IDs "introduced covert channels [Shapiro, 2003]". — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- **Object-capability vs ACL**: a capability is a "communicable, unforgeable token of authority". With forgeable names such as path names, the OS must check the requester's *ambient authority*, while capabilities avoid this. Passing capabilities under least privilege "helps avoid the confused deputy problem". A file descriptor is an example capability. POSIX "capabilities" (e.g., CAP_NET_BIND_SERVICE) are not object capabilities: they are not tied to objects and not transferable. Current systems: Capsicum (FreeBSD), seL4, Fuchsia, Genode, WASI. Discontinued: KeyKOS, EROS, Hydra, iAPX 432. — [Wikipedia: Capability-based security](https://en.wikipedia.org/wiki/Capability-based_security)
- **seL4 property**: the kernel's own memory consumption obeys user-distributed authority, which was "crucial to formally proving … integrity, authority confinement and confidentiality". — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- **Production counter-evidence on pure capabilities**: HongMeng found that capability-mediated access to frequently updated kernel objects (page tables) made anonymous page faults 3.4x slower than Linux. It introduced "address tokens" (mapped pages), giving up "fine-grained operation" restriction and "chain revocation" for those objects. — [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)

### Inferences
- **Why pure capability OSes did not go mainstream:**
  - **Commercial fragility.** Single-vendor companies failed: Key Logic in 1991, and EROS/Coyotos ended with academic funding.
  - **No compatibility story at a time when Unix/Windows ABIs were consolidating.** KeyKOS did emulate POSIX/MVS, but on S/370.
  - **IPC/mode-switch cost on 1990s x86.**
  - **Persistence by checkpointing conflicted with how the industry handled storage and failure.** Explicit files and databases won, and orthogonal persistence complicates upgrades and external I/O consistency. This is background reasoning, not from a fetched source.
  - **Security issues with synchronous IPC (2003)** forced redesigns.
- **What did go mainstream** is a weaker form: capability-like handles inside a conventional OS (fds plus Capsicum, Zircon handles, WASI preopens). Ambient-authority namespaces were removed at sandbox boundaries rather than system-wide.
- **For a new OS,** "no ambient authority" is achievable. Zircon has no global filesystem namespace for a process except what its component is given, and seL4 has nothing but caps. But compatibility layers (Starnix, HongMeng's shim, POSIX libs) inevitably re-introduce a per-process namespace, so the capability boundary has to be drawn at the component, not the syscall. This is an inference.

### Gaps
- No primary source was retrieved for KeyKOS/EROS checkpoint interval and cost (the EROS SOSP 1999 paper, "EROS: a fast capability system", or the KeyKOS papers). Exact EROS IPC figures vs L4 were also not retrieved.
- Hardy's "The Confused Deputy" (ACM SIGOPS OSR, 1988) and Miller/Yee/Shapiro's "Capability Myths Demolished" (2003) were not fetched directly; the Wikipedia article confirms the concepts but not the citations.
- The nature of the 2003 "serious security issues in synchronous IPC designs" was not detailed in the source.

---

## 5. CHERI hardware capabilities: Morello results, CheriBSD, CHERIoT, Microsoft's role, 2025–2026 commercial status, and what CHERI enables for OS design

### Takeaway
CHERI moved from research to first commercial silicon in 2026, but only at the embedded/microcontroller end:
- SCI Semiconductor's ICENI (CHERIoT-Ibex, up to 250 MHz) came back from the fab in March 2026.
- The CHERIoT 1.0 ISA spec was frozen in Nov 2025.
- OpenTitan Earl Grey 2 (announced Jul 2026) will add CHERI.
- Codasip is pivoting its whole business to CHERI SoCs.

Desktop/server-class CHERI is still at the Morello prototype stage. Morello evaluations report real but workload-dependent slowdowns, immature toolchains, and porting blockers. Security value is well quantified by Microsoft: CHERI would have deterministically mitigated at least two-thirds of MSRC's 2019 memory-safety bugs. For OS design, CHERI's key enabler is fine-grained compartmentalisation inside a single address space. CHERIoT RTOS has no processes and no user/kernel split, only compartments linked by sealed capabilities.

### Cited Findings
- **CHERIoT silicon**: "First CHERIoT Silicon!" (4 Mar 2026). SCI Semiconductor's ICENI is the first silicon CHERIoT implementation, a CHERIoT-Ibex core at up to 250 MHz. Features:
  - spatial memory safety and no pointer injection;
  - deterministic use-after-free protection;
  - auditable interrupt state.

  It was shown at Embedded World 2026 and CHERI Blossoms. No customers or mass production are confirmed in the post. The author (Chisnall) is an SCI co-founder. Other CHERIoT implementations are FPGA or simulators: Microsoft CHERIoT SAFE (Arty A7), lowRISC Sonata, Google MPact, and the Sail model. — [cheriot.org](https://cheriot.org/silicon/2026/03/04/cheriot-first-silicon.html)
- **CHERIoT 1.0** released (LWN, 4 Nov 2025). The last ISA change was Dec 2024. CHERIoT Ibex 1.0 implements it; CHERIoT Kudu also implements it but is unreleased. The ISA spans three-stage single-issue to six-stage dual-issue pipelines (roughly the Arm M-profile range). SCI planned "to scale to mass production in the new year". — [LWN](https://lwn.net/Articles/1044915/)
- **lowRISC and Microsoft** formally collaborated (June 2024) to bring CHERIoT-Ibex to production grade. — [lowRISC](https://lowrisc.org/news/lowrisc-and-microsoft-collaborate-to-help-bring-the-revolutionary-cheriot-ibex-core-to-production-grade/)
- **OpenTitan Earl Grey 2** will support CHERI and PQC (July 2026). — [lowRISC](https://lowrisc.org/news/opentitan-earl-grey-2-to-support-cheri-and-pqc/); [GlobeNewswire](https://www.globenewswire.com/news-release/2026/07/14/3326597/0/en/opentitan-earl-grey-2-to-support-cheri-and-pqc.html)
- **lowRISC COSMIC**: a 64-bit CHERI secure enclave with InnovateUK support; first stage completed March 2026. — [lowRISC](https://lowrisc.org/news/lowrisc-and-partners-to-deliver-commercial-quality-open-source-cheri-secure-enclave-with-innovateuk-support/)
- **SCI** announced in 2024 that it would bring CHERI to market as a commercial reality in 2025. — [Design & Reuse](https://design-reuse.com/news/56959/sci-semiconductor-cheri-risc-v-chip.html)
- **Codasip**:
  - Announced CHERI in its 700 family (Oct 2023), "the first commercial implementation of CHERI available for licensing".
  - Donated a CHERI RISC-V SDK to the CHERI Alliance (Oct 2024).
  - Licensed CHERI 700-family IP to EnSilica (Nov 2025).
  - Announced in Apr 2026 the divestment of its low-end RISC-V business to focus on CHERI SoCs and CHERI FPGAs. Closing was not confirmed.

  — [EnSilica](https://www.ensilica.com/?p=12554); [Electronic Specifier](https://electronicspecifier.com/news/codasip-donates-cheri-risc-v-sdk-to-cheri-alliance); [Embedded Computing Design](https://embeddedcomputing.com/technology/processing/semiconductor-ip/codasip-shifts-focus-to-cyber-resilient-socs-divests-low-end-risc-v-business)
- **CHERIoT RTOS (SOSP 2025, Amar et al.)**:
  - Compartments bundle code and globals. There is "no process abstraction and no user/kernel split".
  - One address space is shared by all compartments.
  - Cross-compartment calls use sealed capabilities to export-table entries, unsealed by a trusted "switcher".
  - The heap uses revocation bits, a hardware load filter, and quarantine-until-sweep for use-after-free safety.
  - Allocation capabilities enforce per-compartment quotas.
  - Per-compartment micro-reboot.

  — [Dangling Pointers summary](https://danglingpointers.substack.com/p/cheriot-rtos-an-os-for-fine-grained); [CHERIoT RTOS architecture docs](https://rtos.api-docs.cheriot.org/md_docs_2architecture.html)
- **CHERIoT stack zeroing**: zeroing the shared stack on every cross-compartment call was expensive, so a high-water-mark register limits zeroing to the used portion. — [cheriot.org blog](https://cheriot.org/rtos/stack/programming/2024/05/01/stack-usage.html)
- **CHERIoT hardware paper**: MICRO 2023, "CHERIoT: Complete Memory Safety for Embedded Devices", pp. 641–653. — [Microsoft Research](https://www.microsoft.com/en-us/research/publication/cheriot-complete-memory-safety-for-embedded-devices/)
- **Security value (MSRC)**: the 2020 analysis concluded CHERI "would have deterministically mitigated at least two thirds" of MSRC's 2019 memory-safety issues. — [MSRC 2020](https://msrc.microsoft.com/blog/2020/10/security-analysis-of-cheri-isa). Breakdown: 31% from default CHERI, +24% with Cornucopia temporal safety, +≥12% with uninitialised-access protection. — [Mon CHÉRI, arXiv 2407.08663](https://arxiv.org/pdf/2407.08663). Spatial safety alone (CheriABI) gives about 43% when composed with existing mitigations. — [MSRC 2022 "An Armful of CHERIs"](https://msrc.microsoft.com/blog/2022/01/an_armful_of_cheris)
- A Cambridge desktop-ecosystem study found 73.8% of past security advisories and patches would have been substantially mitigated. — [Light Blue Touchpaper, Nov 2021](https://www.lightbluetouchpaper.org/2021/11/11/report-assessing-the-viability-of-an-open-source-cheri-desktop-software-ecosystem/)
- **Morello performance**:
  - **Allocators**: on Morello with CheriBSD 22.12, comparing hybrid and purecap allocator performance "does not currently appear to be meaningful", attributed as much to immature compilers and prototype hardware as to capabilities. — [arXiv 2303.15130](https://arxiv.org/pdf/2303.15130)
  - **MicroPython**: geometric-mean slowdown went from about 5x to 1.7x after optimisation (worst case 100x → 2x). — [Glasgow VMIL'23](https://www.dcs.gla.ac.uk/~jacobd/docs/UPython_CHERI_Optimisation_VMIL23.pdf). A search snippet also reported a "73% slowdown" for an initial port, which is inconsistent with this. Treat the 1.7x post-optimisation figure as the authoritative one.
  - **CheriBSD benchmarking guidance**: use the special "Benchmark ABI" (aarch64cb). Debug kernel options (WITNESS) add substantial overhead. — [CheriBSD docs](https://www.cheribsd.org/getting-started/23.11/benchmarking/)
- **Defence evaluation of Morello (Faily, arXiv Apr 2025)**: 15 teams over 12 months.
  - Blockers: dependencies, a knowledge premium, missing utilities, performance, platform instability, technical debt.
  - Enablers: tool assistance, improved code quality, trivial porting.
  - Misconfiguration risks: state leaks, memory leaks, UAF, unsafe defaults, toolchain instability.
  - Reported numbers (from the PDF per search snippet): 35% reduced throughput for one popular open-source RPC framework, and about 20% execution-time increase for one team's small-chunk memory processing.

  — [arXiv 2504.17904](https://arxiv.org/abs/2504.17904)

### Inferences
- **For OS design, CHERI changes the cost model.** Protection domains no longer need separate page tables, so a cross-compartment call can be a sealed-capability jump through a small trusted switcher instead of a trap plus address-space switch. This is the hardware realisation of what HongMeng approximated with PKS/watchpoint domains (IC1).
- **It also enables a single-address-space OS** with per-object bounds. That makes zero-copy sharing a matter of passing a bounded capability, and makes capability revocation a heap-sweep problem (CHERIoT's revocation bits and quarantine), not a TLB-shootdown problem.
- **Commercial reality in Oct 2026:**
  - embedded RISC-V parts (ICENI) are at first silicon or early production;
  - IP is licensable (Codasip 700, CHERIoT-Ibex);
  - a root-of-trust roadmap exists (OpenTitan EG2);
  - no application-class (Linux/desktop) CHERI silicon is announced for production.

  A new OS targeting general-purpose hardware cannot assume CHERI. It can design its compartment and capability abstractions so that a CHERI backend is a drop-in for page-table isolation.

### Gaps
- No primary number was retrieved for the CHERIoT cross-compartment call cost in cycles, CHERIoT-Ibex area overhead, or Morello compartment-switch cost. These are in the MICRO 2023 and SOSP 2025 papers, which were not fetched.
- Arm's official position on Morello after the evaluation program, and any Arm commitment to CHERI in a future architecture, were not found.
- The size, membership and 2025–2026 milestones of the CHERI Alliance were not retrieved, nor UKRI Digital Security by Design final-report outcomes.
- ICENI process node, pricing, volume and named customers are not public in the sources found.

---

## 6. Synthesis: which microkernel/capability design choices are now settled best practice

### Takeaway
Settled after 30 years:
- a minimal kernel with user-level drivers;
- capabilities, not IDs or ACLs, as the kernel's only authority;
- port-like endpoints with synchronous call/reply plus asynchronous notifications;
- shared memory for bulk data;
- explicit, capability-controlled kernel memory (no hidden kernel heap);
- an event-driven, mostly non-preemptible kernel with bounded operations;
- in-kernel fixed-policy scheduling made accountable through scheduling-context capabilities;
- a high-level-language implementation with a fastpath.

Contested or unsolved:
- multicore (big lock vs fine-grained vs multikernel, especially with verification);
- how pure the isolation must be (HongMeng's configurable isolation classes vs seL4's uniform address-space isolation);
- whether capability indirection should cover hot kernel objects (HongMeng: no);
- how to get compatibility without re-importing a monolith.

The decisive lesson from every deployed system is that compatibility (Linux ABI and drivers) and crossing-frequency engineering, not IPC microbenchmarks, decide whether a microkernel ships.

### Cited Findings
- **Minimality, user-level drivers, and capability-mediated endpoints are retained or adopted across all modern L4s.** Long IPC, IPC timeouts, clans & chiefs, virtual TCB arrays, assembler fastpaths, and hierarchical process management are abandoned. — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- "The key microkernel performance metric, IPC latency, has remained essentially unchanged in terms of clock cycles" over 20 years, and "the code size has essentially remained constant". — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- "There is one concept that has, so far, resisted any satisfactory abstraction: time". In-kernel priority round-robin is "the last major holdout of policy in the kernel" (2013). It was addressed by MCS, whose functional-correctness proof on RISC-V was completed 29 Jun 2026. — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf); [seL4 News 2026](https://sel4.systems/news/2026.html)
- Formal verification "increased the importance of minimality" and drove the event kernel, standard calling convention, and C. The authors "do not think that this has led to tradeoffs which we would consider inferior when ignoring verification". — [SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)
- HongMeng's design table summarises the production deviations from microkernel orthodoxy:

  | Area | Orthodox microkernel | HongMeng |
  |---|---|---|
  | Minimality | Minimal | Retained |
  | IPC | Fastpath | Enhanced: RPC with resource accounting |
  | Isolation | Uniform userspace | Flexibilized: isolation classes |
  | Composition | Static multi-server | Flexibilized: coalescable |
  | Access control | Capability-based | Extended: address tokens |
  | Memory | Userspace paging | Enhanced: central manager + policy-free kernel paging |
  | App interface | POSIX subset | Extended: Linux ABI shim |
  | Drivers | Transplanted/VM | Enhanced: Linux driver container + twin drivers |

  — [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)
- "Compatible first, then nativize gradually … only by being compatible at first can a new OS be widely deployed." — [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf). QNX's exit from phones for "limited compatibility and performance" points the same way. — [same](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)
- Fuchsia, a capability microkernel OS from a company with effectively unlimited resources, built Starnix to run unmodified Linux binaries. — [fuchsia.dev Starnix](https://fuchsia.dev/fuchsia-src/concepts/starnix)
- The highest-volume microkernel deployments are all embedded or appliance-class with a controlled software stack:
  - OKL4: >1.5B modems by 2012 ([Wikipedia: L4](https://en.wikipedia.org/wiki/L4_microkernel_family));
  - QNX: >275M vehicles by Dec 2025 ([QNX](https://www.accessnewswire.com/newsroom/en/electronics-and-engineering/qnx-embedded-technology-now-powering-more-than-275-million-vehicles-on-1117036));
  - Minix 3: Intel ME ([Wikipedia: Minix 3](https://en.wikipedia.org/wiki/Minix_3));
  - Apple sepOS ([Wikipedia: L4](https://en.wikipedia.org/wiki/L4_microkernel_family)).
- "Complete formal verification using interactive theorem proving is unsustainable due to the rapid growth in code size and functionalities" for a general-purpose OS (HongMeng). seL4's ITP cost is about US$400/LoC for about 10k LoC. — [HongMeng OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf); [Wikipedia: L4](https://en.wikipedia.org/wiki/L4_microkernel_family)

### Inferences
**Settled best practice for a new OS designed in 2026** (synthesised from the above):
1. **Kernel scope.** Threads/scheduling, address spaces, IPC endpoints and notifications, interrupt delivery to user space, timer and interrupt-controller drivers, and capability management. Nothing else.
2. **Authority.** Object capabilities as the only kernel authority, with explicit derivation and revocation (a CDT or equivalent). There is no ambient namespace in the kernel, and POSIX-style namespaces live in user-level servers or compatibility layers.
3. **Kernel memory.** No hidden kernel heap. Kernel objects are carved from user-supplied memory (Untyped/retype) or from strict per-domain quotas (Fiasco.OC, CHERIoT allocation capabilities, Genode-style resource trading). This is the prerequisite for provable isolation and for DoS-resistance.
4. **IPC.** Endpoints, not thread IDs. Synchronous call/reply with direct switch, subject to priority. Asynchronous bitmask notifications for events and IRQs. Small register or virtual-register messages. Shared-memory rings for bulk data. No timeouts, no in-kernel buffering, no long IPC. Account consumed resources to the root caller (MCS scheduling contexts; HongMeng's time, energy and memory accounting).
5. **Kernel structure.** Event-based single kernel stack, mostly non-preemptible with preemption points, all operations bounded. Written in a verifiable language: C with proofs, or Rust as a newer option. The fastpath is in that language, not assembly.
6. **Time.** Scheduling-context capabilities (budget/period), passed with IPC, so that servers run on the client's budget.
7. **Isolation as configuration.** Treat the isolation of a given service as a deployment decision, not a design constant. The same service should build as a separate address space, a hardware-domain compartment (PKS/POE/CHERI), or coalesced with a partner. Plan to coalesce FS + VM/page cache, because file-backed mapping makes them inseparable on hot paths.
8. **Hot-path co-management.** For high-frequency kernel objects (page tables, poll sets), allow "policy precomputed by user-level server, mechanism executed by kernel": pre-allocated page pools and logs. Do not make every update a capability invocation.
9. **Compatibility from day one.** A Linux syscall-ABI personality (Starnix- or HongMeng-shim-style) holding central fd and poll state. Also a way to host unmodified Linux drivers in a user-level container, with native data-plane twins for the few performance-critical devices.
10. **Multicore.** No settled answer. Options: a big lock (simple, verifiable, but HongMeng hit its limits at phone syscall rates), fine-grained locking (HongMeng), or a multikernel/clustered design (seL4 proposals, Neutrality Atoll). Choose deliberately, and per target core count.
11. **Hardware trends to exploit.** Tagged TLBs (ASID/PCID), intra-address-space protection keys (Intel PKS/MPK, Arm POE), IOMMU/SMMU for user-level drivers, and CHERI where available. Design the compartment abstraction so that the backend (page table, protection key, or CHERI capability) is swappable.
12. **Assurance strategy.** Full ITP verification is proven feasible for about 10k LoC kernels (seL4) but not for large, fast-growing general-purpose codebases (HongMeng). Keep the verified core tiny and use automated or semi-formal methods for the rest.

### Gaps
- No comparative study was found that quantifies big-lock vs fine-grained vs multikernel microkernel scalability on modern 64+ core hardware.
- No source was found evaluating Rust-implemented microkernels (Redox, or Rust-based seL4 user space via rust-sel4) for performance or assurance against C+proof approaches.
- Arm POE (Permission Overlay Extension) and Intel PKS adoption in shipping microkernels, beyond HongMeng's use of PKS and ARM watchpoints, was not researched.
