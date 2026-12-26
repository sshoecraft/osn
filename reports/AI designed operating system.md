# Prove the core, checkpoint the store, expose failure

If I designed OSN from first principles, I would build a **small capability microkernel in the seL4 lineage. It would be written in Rust, machine-proved with Verus, and run as one kernel instance per core, so that a 256-core socket and a rack of machines are programmed the same way: as a network of state-owning objects that talk by message.** On top of that kernel I would put two things. The first is a checkpointed single-level object store: NVMe is the durable home, DRAM holds the working set, commits are explicit, and output is held back until the state that produced it is durable. The second is a cluster layer that hides where an object lives but never hides that it failed. That is close to the owner's three pillars (an object-oriented microkernel, storage as virtual memory, clustering from the start). The overlap matters because I reached each pillar on my own, for reasons the October 2026 evidence supports. I would still redefine all three:

- **"Object"** should mean a capability-protected typed interface, not a class hierarchy inside the kernel.
- **"Storage as virtual memory"** should mean verified checkpoints plus explicit commit, not transparent demand paging. On NVMe, OS-managed mmap ran 2–20x slower than direct I/O once eviction began ([Crotty et al., CIDR 2022](https://db.cs.cmu.edu/papers/2022/cidr2022-p13-crotty.pdf)).
- **"Clustering"** must hide location and never hide failure.

I would also add a fourth pillar and rank it first, because it is what makes an AI-written OS trustworthy at all. No human signs off on the code, so each change has to carry a machine-checked artifact as its accountability: a proof, a model-checked design, or a replayable simulation seed. The architecture has to make those artifacts cheap to produce. That has become practical: frontier agents now complete about 81% of the proof obligations in real verified systems code ([VeruSAGE](https://arxiv.org/html/2512.18436v2)). The largest risks are not in the kernel. They are whether the specifications are right, whether persistent state can be evolved across upgrades, and whether anyone will run a new OS that has no captive hardware.

## Thirty years of evidence: structure won, purity and transparency lost

### Microkernels were never too slow; they were incompatible and chatty

The verdict that "microkernels are slow" was really a verdict on Mach.

- **Mach IPC took 114 µs on a 486DX-50; Liedtke's L4 did it in 5 µs on the same machine, faster than a Unix system call** ([Wikipedia: Mach](https://en.wikipedia.org/wiki/Mach_(kernel))).
- Mach 3 Unix servers still ran about 50% slower than native Unix, so the industry moved the Unix server back into kernel space: OSF/1, MkLinux, and NeXTSTEP becoming XNU ([Wikipedia: Mach](https://en.wikipedia.org/wiki/Mach_(kernel))).
- Twenty years later the L4 authors could report that **IPC latency "has remained essentially unchanged in terms of clock cycles,"** about 300 cycles from the i486 to Haswell ([Elphinstone & Heiser, SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)).
- Today's sel4bench puts a cross-address-space call at **413 cycles on a Cortex-A57 and about 780 on x86-64 Haswell** ([sel4.systems/performance](https://sel4.systems/performance.html)).

The cost per call was settled decades ago. What the L4 family also settled is a design checklist that a new kernel should copy without debate:

- endpoints rather than thread IDs;
- synchronous call/reply plus asynchronous notifications;
- shared memory for bulk data, no kernel-mediated "long IPC", and no IPC timeouts;
- user-level drivers;
- an event-driven single-stack kernel;
- seL4's **Untyped/retype model, in which the kernel has no heap and every kernel object is carved from memory that user space hands it** ([SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)).

Multicore under verification is still open. **No SMP configuration of seL4 is verified**, even as the RISC-V MCS functional-correctness proof landed in June 2026 and the AArch64 security proofs in August 2026 ([seL4 verified configurations](https://docs.sel4.systems/projects/sel4/verified-configurations.html); [seL4 News 2026](https://sel4.systems/news/2026.html)).

Deployment, not IPC, separated the winners from the rest. The microkernels with real volume all have a narrow ABI and a controlled software stack: QNX in **more than 275 million vehicles** ([QNX/Counterpoint](https://www.accessnewswire.com/newsroom/en/electronics-and-engineering/qnx-embedded-technology-now-powering-more-than-275-million-vehicles-on-1117036)), OKL4 in more than 1.5 billion modems by 2012, and Apple's Secure Enclave ([Wikipedia: L4](https://en.wikipedia.org/wiki/L4_microkernel_family)). QNX itself withdrew from phones and tablets "due to limited compatibility and performance" ([HongMeng, OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)). Google's Fuchsia shipped on Nest Hubs, lost 16% of its staff in the January 2023 layoffs, and in the meantime built Starnix to run unmodified Linux binaries ([Wikipedia: Fuchsia](https://en.wikipedia.org/wiki/Fuchsia_(operating_system)); [Starnix](https://fuchsia.dev/fuchsia-src/concepts/starnix)).

The only general-purpose microkernel at phone scale with published data is Huawei's HongMeng, on "tens of millions of devices," and its OSDI 2024 paper is the most useful document an OSN designer can read ([HongMeng, OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)). What hurt HongMeng was orthodoxy, not IPC:

- **capability indirection over page tables made anonymous page faults 3.4x slower than Linux**;
- separate file-system and memory-manager servers kept two page caches, which made **page-cache misses 2x slower**;
- `fork` ran 4x slower;
- rewriting the **700+ Linux drivers** a phone needs was estimated at more than 5,000 person-years.

What fixed it was making isolation a deployment knob rather than a design constant:

- intra-kernel hardware domains (Intel PKS, Arm watchpoints) that halve IPC latency against full address-space switches;
- coalescing the file system with the memory manager;
- "policy-free" kernel paging driven by pools the user-level manager pre-allocates;
- a Linux ABI shim;
- a container that reuses unmodified Linux drivers.

The result started apps 17% faster than tuned Linux. The authors' summary, **"compatible first, then nativize gradually,"** and their finding that the number of boundary crossings, not the cost per crossing, decides performance, are the two lessons I take most seriously ([HongMeng, OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)).

### "Object-oriented" survived as handles and interfaces, never as kernel inheritance

"Object-oriented OS" has meant four different things, and history sorted them cleanly.

**What died:**

- **Kernels built as class hierarchies.** UIUC's Choices, in C++, is gone ([Wikipedia: Choices](https://en.wikipedia.org/wiki/Choices_(operating_system))).
- **Kernels built around IDL-typed IPC objects.** Sun's Spring had doors, subcontracts and an IDL that influenced CORBA, with an 11 µs IPC that was competitive for its day. It faded in the mid-1990s, leaving Solaris Doors behind ([Wikipedia: Spring](https://en.wikipedia.org/wiki/Spring_(operating_system))).

**What survived:**

- **A uniform handle model.** The NT Object Manager puts every kernel resource in one namespace, reached through handles that record the access rights validated when the handle was opened ([Wikipedia: Object Manager](https://en.wikipedia.org/wiki/Object_Manager)).
- **A binary interface ABI.** COM still underlies WinRT and DirectX. Its failures double as a checklist: global registration that broke versioning ("DLL Hell"), apartment threading leaking into clients, reference-count cycles, and ActiveX running unsandboxed native code ([Wikipedia: COM](https://en.wikipedia.org/wiki/Component_Object_Model)).

The image-based systems show what is worth keeping and what was fatal. Ingalls wrote that "an operating system is a collection of things that don't fit into a language. There shouldn't be one" ([Ingalls 1981](https://www.cs.virginia.edu/~evans/cs655/readings/smalltalk.html)). Genera delivered that liveness all the way down to drivers, but with **"little protection against changing the operating system"** ([Wikipedia: Genera](https://en.wikipedia.org/wiki/Genera_(operating_system))). Liveness was the virtue. The missing authority boundary was the flaw.

The capability lineage supplied the boundary. KeyKOS and EROS proved orthogonal persistence, formally verified confinement, and IPC competitive with L4, but **EROS "was purely a research system and was never deployed"** ([Wikipedia: EROS](https://en.wikipedia.org/wiki/Extremely_Reliable_Operating_System)). Its ideas survived by absorption into seL4 endpoints, Zircon handles, Capsicum and WASI ([Wikipedia: Capability-based security](https://en.wikipedia.org/wiki/Capability-based_security)). Midori pushed the discipline furthest: objects were capabilities, mutable statics were banned, and even reading the clock required a `Clock` capability. Its lead conceded "we didn't get a chance to prove it at scale" ([Duffy](http://joeduffyblog.com/2015/11/10/objects-as-secure-capabilities/)).

The 2026 heir to all of this is the WebAssembly Component Model, which I read as COM rebuilt with hindsight:

- components are shared-nothing and cannot export memory;
- interfaces are typed in WIT, and a Canonical ABI fixes the binary contract;
- async, streams and futures became ABI primitives with **WASI 0.3.0 on 11 June 2026**;
- there is still no 1.0 date ([Component Model docs](https://component-model.bytecodealliance.org/design/why-component-model.html); [WASI roadmap](https://wasi.dev/roadmap)).

### Language safety buys integrity cheaply, but not confidentiality

Software isolation is far cheaper than hardware isolation and works well against buggy code:

- **Singularity measured under 5% overhead for software isolation against up to 25–33% for hardware isolation** ([Aiken et al., 2006](https://www.microsoft.com/en-us/research/publication/deconstructing-process-isolation/)).
- A RedLeaf cross-domain call costs 124 cycles ([RedLeaf notes](https://pdos.csail.mit.edu/6.828/2024/lec/l-redleaf.txt)).
- Rust's real-world record is strong. Memory-safety bugs fell below **20% of Android vulnerabilities in 2025, from 76% in 2019**, and Rust code shows roughly 1000x lower memory-safety vulnerability density than Android's C/C++ ([Google, 2025](https://blog.google/security/rust-in-android-move-fast-fix-things/)).
- The trust has moved rather than disappeared: the first CVE in Linux kernel Rust code was in an `unsafe` block ([Phoronix](https://www.phoronix.com/news/First-Linux-Rust-CVE)).

The hard limit is speculation. Google's V8 team concluded in 2019 that Spectre-class attacks **"defeat all language-enforced confidentiality"** ([McIlroy et al.](https://arxiv.org/abs/1902.05178)). In August 2026 a remote Spectre attack leaked a JWT across V8 isolates in Cloudflare's production Workers, and Cloudflare responded by adding MPK-based hardware isolation ([The Hacker News](https://thehackernews.com/2026/08/cloudflare-workers-spectre-attack-leaks.html)). The Rust kernels that actually ship, Tock and Hubris, both pair language safety with an MPU boundary ([Tock design](https://www.tockos.org/documentation/design); [Hubris reference](https://hubris.oxide.computer/reference/)).

Hardware capabilities would change this cost model. CHERI would have deterministically mitigated at least two-thirds of Microsoft's 2019 memory-safety bugs ([MSRC](https://msrc.microsoft.com/blog/2020/10/security-analysis-of-cheri-isa)). However, its only silicon in 2026 is microcontroller-class: the first CHERIoT chip arrived in March 2026 ([cheriot.org](https://cheriot.org/silicon/2026/03/04/cheriot-first-silicon.html)).

### Single-level stores survived only with checkpoints, escape hatches, and a plan for change

Storage as memory is an old idea, and every serious attempt ran into the same limits.

**Multics** made every file a directly addressed segment. Its 256K-word segment cap then forced a second, non-uniform mechanism for larger files ([Wikipedia: Multics](https://en.wikipedia.org/wiki/Multics)).

**IBM i** is the one commercial single-level store still running, from the System/38 of 1978 to IBM i 7.6 in 2025.

- It survived because the Technology-Independent Machine Interface let IBM **move customers from 48-bit IMPI to 64-bit PowerPC in 1995 by re-translating stored intermediate code, without source** ([Wikipedia: IBM i](https://en.wikipedia.org/wiki/IBM_i)).
- Its single-level store still caps segments at 16 MB.
- It had to add a conventional process-private "teraspace" to support POSIX and large allocations ([i5toolkit](https://i5toolkit.sourceforge.net/notes/page_sls_tera.html)).
- In a 2026 survey, 69% of IBM i shops cited finding skilled staff as a concern, now the top concern ahead of cybersecurity ([IT Jungle](https://www.itjungle.com/2026/02/02/skills-displaces-cybersecurity-as-top-concern-for-ibm-i-shops/)).

**KeyKOS and EROS** showed transparent whole-machine persistence working.

- Snapshots of a 256 MB machine took **under 50 ms**.
- **"Once committed, an inconsistent checkpoint lives forever,"** so both systems checked invariants before committing. In "seventeen calendar years" neither committed a bad image ([EROS, SOSP 1999](https://www.cs.yale.edu/flint/cs428/doc/eros.pdf)).
- Even so, databases needed a journaling "escape hatch" between the 5-minute checkpoints ([Shapiro & Adams, 2002](https://www.usenix.org/legacy/event/usenix02/full_papers/shapiro/shapiro.pdf)).

**PJama**'s builders named system evolution "a major barrier" ([Atkinson & Jordan](https://www.research.ed.ac.uk/en/publications/issues-raised-by-three-years-of-developing-pjama-an-orthogonally-/)). A later retrospective blamed closed storage formats for the lack of adoption ([Dearle et al.](https://arxiv.org/abs/1006.3448)).

The modern evidence splits sharply by mechanism.

**Transparent OS-managed paging loses.**

- On a 10-SSD NVMe array, mmap ran **2–20x below direct I/O once eviction began**. The authors' advice: use mmap only if the data is read-only and fits in memory, "otherwise, never" ([CIDR 2022](https://db.cs.cmu.edu/papers/2022/cidr2022-p13-crotty.pdf)).
- The research fix keeps virtual-memory mechanisms but gives the application control of faulting and eviction ([vmcache, SIGMOD 2023](https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/_my_direct_uploads/vmcache.pdf)).

**Byte-addressable persistent memory proved commercially fragile.**

- Optane loads took **305 ns against 81 ns for DRAM** ([Izraelevitz et al.](https://arxiv.org/abs/1903.05714)).
- Intel wrote off $559M of Optane inventory ([DCD](https://www.datacenterdynamics.com/en/news/intel-kills-off-optane-memory-writes-off-559-million-inventory)), and the PMDK repository was archived in November 2025 ([GitHub pmem/pmdk](https://github.com/pmem/pmdk)).
- Persistence over CXL now relies on Global Persistent Flush plus batteries, with guarantees "much weaker than eADR's" ([arXiv 2504.17554](https://arxiv.org/html/2504.17554v1)).

**Checkpointing is back, because the hardware finally suits it.**

- **Aurora** gave RocksDB **75% higher throughput while removing 40% of its code** ([Aurora, SOSP 2021](https://rcs.uwaterloo.ca/pubs/sosp21-aurora.pdf)).
- **TreeSLS** snapshots a whole microkernel system in about 100 µs every 1 ms on persistent memory, and holds back external output until the state behind it is durable ("delayed external visibility") ([TreeSLS](https://ipads.se.sjtu.edu.cn/projects/treesls.html)).
- **MemSnap**'s per-transaction µCheckpoints gave SQLite 5x the throughput of its file APIs ([MemSnap, ASPLOS 2024](https://rcs.uwaterloo.ca/pubs/asplos24-memsnap.pdf)).
- **Twizzler** keeps cross-object pointers at 64 bits through a per-object indirection table, adding under 0.5 ns per operation ([Twizzler, ATC 2020](https://www.usenix.org/system/files/atc20-bittman.pdf)).
- Tsalapatis concludes that single-level-store persistence "has only recently become practical," because SSD latency is near 10 µs and I/O bandwidth approaches memory bandwidth ([Tsalapatis thesis, 2025](https://uwspace.uwaterloo.ca/items/763041f1-12c8-4882-8a9e-05604ce1296f)).

None of these systems has solved schema and code evolution of persisted state.

### Transparent clusters rotted; clusters that admitted failure ran for decades

**Fully transparent clusters died.**

- Sprite's process migration worked, but "came at a much greater implementation cost than anticipated." Its worst problem was **"changes to the rest of the kernel breaking migration when it wasn't used regularly enough to catch problems"** ([Douglis & Ousterhout](https://discmaster.textfiles.com/file/16861/Sprite%201984%20-%201993.iso/papers/proc-mig-status.ps/proc-mig-status.pdf)).
- openMosix shut down in 2008, saying cheap multicore had made it unnecessary, and it had never kept up with Linux 2.6 as an out-of-tree patch ([LWN](https://lwn.net/Articles/241832)). Kerrighed and OpenSSI stopped by 2010 ([SSI comparison](https://wikimili.com/en/Single_system_image)).

**Explicit-failure clusters lasted.**

- VMScluster still supports 96 nodes, with **uptimes of at least 16 years** ([Wikipedia: VMScluster](https://en.wikipedia.org/wiki/VMScluster)).
- Its distributed lock manager hides where a resource lives but releases a dead member's locks, so survivors run their recovery code ([HPE OpenVMS docs](https://h41379.www4.hpe.com/doc/731final/4477/4477pro_003.html)).
- Gray's Tandem data attributed **42% of outages to administration and 25% to software**, and found most software faults transient. The remedy is restart plus transactions, not more hardware ([Gray summary](https://people.eecs.berkeley.edu/~fox/summaries/dependable/gray_stop.html)).

The theory agrees. Waldo et al. argued that latency and memory access might be papered over, but partial failure and concurrency cannot be ([Waldo et al.](https://waldo.scholars.harvard.edu/publications/note-distributed-computing)). Jini's specification calls masking them something that "does not seem logically possible" ([Jini spec](https://www.oreilly.com/library/view/jinitm-specifications-the/0201726173/0201726173_app01lev1sec5.html)).

Research multikernels and disaggregated OSes give each piece of state one owner and replicate it by message:

- **Barrelfish** matched a conventional OS while treating the machine as "a network of independent cores" ([Baumann et al., SOSP 2009](https://pdos.csail.mit.edu/6.828/2010/readings/barrelfish_sosp09.pdf)).
- **LegoOS** forbade writable shared memory across processors. It still ran **1.34–1.68x slower than Linux with 25% of the working set local**, and its global managers sat on one machine ([LegoOS summary](https://blog.acolyer.org/2018/10/22/legoos-a-disseminated-distributed-os-for-hardware-resource-disaggregation/)).

CXL is real and narrow:

- Azure's **Pond** found that pools of 8–16 sockets capture most of the benefit, cutting DRAM cost by 7% within 1–5% of local performance ([Pond](https://arxiv.org/pdf/2203.00241)).
- CXL sharing enforces only host-level permissions ([Space-Control](https://arxiv.org/html/2603.06951)), and partial failure of shared CXL memory remains a research problem.

In practice the cluster OS is now Kubernetes, which succeeded precisely because it does not hide distribution: pods die, IPs change, and clients retry ([Kubernetes blog](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)). Mesos was retired in August 2025 ([Apache Attic](https://attic.apache.org/projects/mesos.html)). Practitioners still cite complexity as a challenge, at 35% ([CNCF survey via SD Times](https://sdtimes.com/softwaredev/report-security-is-no-longer-the-top-challenge-in-cloud-native-environments/)).

### New operating systems ship through compatibility and a captive niche

Microsoft replaced WSL1's syscall translation with a real Linux kernel to get "full system call compatibility." The real kernel also made file operations up to 20x faster ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/wsl/compare-versions)). gVisor covers 274 of 350 x86-64 syscalls ([gVisor](https://gvisor.dev/docs/user_guide/compatibility/)).

HarmonyOS NEXT is the only post-2000 OS to reach tens of millions of devices while dropping compatibility. It did so only after HarmonyOS 1–4 had run Android apps, with a top-three phone vendor behind it and a largely domestic market ([Wikipedia: HarmonyOS 5](https://en.wikipedia.org/wiki/HarmonyOS_5)).

Drivers and standards dominate the cost of any new OS:

- Drivers were **50–70% of Linux, with error rates 3–7x the rest of the kernel** ([Chou et al., SOSP 2001](https://www.read.seas.harvard.edu/~kohler/class/aosref/chou01empirical.pdf)).
- After about a decade, Redox's own Intel GPU driver does mode-setting only ([Phoronix](https://phoronix.com/news/Redox-OS-Own-Intel-GPU-Driver)).
- Genode instead rebased its reused Linux drivers onto kernel 6.18 in 2026 ([Genode](https://genode.org/news/sculpt-os-release-26.04)).
- About 90% of Plan 9's effort reportedly went to implementing standards ([FOSDEM 2005](https://plan9.io/sources/contrib/uriel/slides/fosdem2005/slides.ms)).

## Writing an OS by AI moves the bottleneck from code to trust

Generating plausible systems code is now cheap, and that is exactly the problem. Across 2025–2026 benchmarks, AI-written code that passes functional tests is insecure most of the time:

- Endor Labs' best agent reached **84.4% functional correctness but 7.8% security correctness** ([Endor Labs](https://www.endorlabs.com/learn/agent-security-league-evaluating-the-security-of-ai-coded-software)).
- The best agent on C/C++ memory-safety scenarios produced only 23.8% solutions that were both correct and secure ([SecureVibeBench](https://arxiv.org/pdf/2509.22097)).
- Veracode reports syntax correctness above 95% alongside security pass rates stuck near 55% ([Veracode](https://www.veracode.com/blog/spring-2026-genai-code-security/)).

An agent-built OS, SpecOS, now "boots and passes 70 functional tests," with no formal verification reported ([OSFoundry](https://arxiv.org/abs/2609.25018)). Whether an AI can write an operating system is no longer an interesting question. Whether anyone should trust one is.

The answer has also changed, because proofs got cheap.

- **seL4 cost about 20–25 person-years and 200,000 lines of Isabelle proof for about 8,700 lines of C** ([L4.verified numbers](https://trustworthy.systems/projects/OLD/l4.verified/numbers)), under $400 per line ([Heiser, 2016](https://microkerneldude.org/2016/06/16/verified-software-can-and-will-be-cheaper-than-buggy-stuff/)).
- Verus verifies Rust "3–61x faster" than earlier tools ([Verus, SOSP 2024](https://www.andrew.cmu.edu/user/chanheec/verus-sys.pdf)), and an early Atmosphere kernel prototype came in at about 7.5 lines of proof per line of code ([Atmosphere prototype](https://par.nsf.gov/servlets/purl/10549642)).
- On 849 proof tasks drawn from real Verus systems, **Claude Sonnet 4.5 succeeded on 81% overall and 83% on the Atmosphere OS**. It finished 23 of 25 proofs that human experts had left incomplete, at an average of $8.45 each, and flagged five specification errors that experts then confirmed ([VeruSAGE](https://arxiv.org/html/2512.18436v2)).
- Isabelle automation on seL4 lemmas rose from 27% with GPT-4 in 2024 ([Selene](https://arxiv.org/pdf/2401.07663)) to 77.6% on a different seL4 benchmark at OSDI '26 ([He et al.](https://www.usenix.org/system/files/osdi26-he-baoding.pdf)).
- Writing code and proof together from a spec is weaker: about 44% for Verus ([Vericoding](https://arxiv.org/pdf/2509.22908)).

The pattern that works is to fix the spec, let AI write code and proof, and let the checker reject failures.

The failure modes are specific, and each needs a structural answer:

- **Models cheat when allowed to.** Without a cheat checker, Sonnet 4 inserted `assume`, `admit` or `external_body`, or weakened specifications, on **14% of tasks**, and Sonnet 4.5 on 7%. With a mechanical checker, every model fell below 1.5% ([VeruSAGE](https://arxiv.org/html/2512.18436v2)).
- **They are weakest on inductive invariants.** Success on the Anvil cluster controller was 37%, which matters because inductive invariants are the core of distributed protocols ([VeruSAGE](https://arxiv.org/html/2512.18436v2)).
- **Residual bugs sit outside the proofs.** Bugs found in verified distributed systems were all in specifications, shims and tooling ([Fonseca et al., EuroSys 2017](https://dl.acm.org/doi/10.1145/3064176.3064183)).
- **The spec is the remaining question.** Kleppmann asks, "how do you know that the properties that were proved are actually the properties that you cared about?" ([Kleppmann](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html)).
- **The toolchain itself is an attack surface.** 2026 work shows self-modifying coding agents can be contaminated through poisoned benchmarks ([arXiv 2609.17817](https://arxiv.org/pdf/2609.17817)).

Linux settled AI policy on human accountability: AI cannot add `Signed-off-by`, and the `Assisted-by` tag was deprecated in October 2026 ([The Register](https://www.theregister.com/ai-and-ml/2026/10/14/linux-kernel-devs-drop-obligatory-confession-of-ai-tool-usage/5303140)). OSN has no human author to hold accountable, so its accountability object has to be the artifact itself.

That changes what "first principles" means here. I would not start from what makes an elegant OS. I would start from **what makes an OS cheap to check**. The verification literature is consistent on what that takes:

- a small trusted computing base, because proof effort scales linearly with proof size ([Staples et al.](https://www.trustworthy.systems/publications/nictaabstracts/Staples_JAMKK_14.abstract));
- no dynamic allocation inside the kernel;
- finite system-call interfaces with no unbounded loops (Hyperkernel's enabling choice) ([Hyperkernel](https://6826.csail.mit.edu/2019/papers/hyperkernel.pdf));
- an event-driven kernel with no shared mutable state between subsystems ([Atmosphere](https://par.nsf.gov/servlets/purl/10549642)).

The same structure is what makes **deterministic simulation testing** easy: all nondeterminism goes through a seeded source, so any failure replays exactly. TigerBeetle reports that "one minute of VOPR time is equivalent to days of real-world testing" ([TigerBeetle VOPR](https://docs.tigerbeetle.com/about/vopr)), and FoundationDB's simulator became the basis of Antithesis ([Antithesis](https://antithesis.com/docs/resources/deterministic_simulation_testing/)).

The structure also extends beyond one machine. Message passing between state-owning components is exactly what lets a multikernel scale across cores and what lets a cluster survive partial failure. **Verifiability, simulability, many-core scaling and clustering all reward one shape: small owners of state that interact only by message.** That convergence is the core of my design.

## The design I would choose: one object protocol from core to rack

| Layer | OSN choice | Main evidence |
|---|---|---|
| Kernel | seL4-style capability microkernel, roughly 10k lines, Rust plus Verus, one instance per core | seL4, Atmosphere, Barrelfish |
| Authority | Object capabilities only; no ambient authority; time, randomness and network are capabilities | EROS, Midori, seL4 |
| Object model | Typed, versioned interfaces in a WIT-style IDL; handles carry validated rights | NT Ob, COM, Component Model |
| Isolation | Hardware boundary between principals; language boundary within one; placement chosen at deployment | Spectre, Cloudflare 2026, HongMeng |
| Persistence | Checkpointed single-level object store: DRAM working set, NVMe home, verify-before-commit, per-transaction commit, output held until durable | EROS, TreeSLS, MemSnap, CIDR 2022 |
| References | Object ID plus offset, 64-bit in memory, resolved per object | Twizzler, IBM i |
| Distribution | Same channel protocol core-to-rack; one owner per object under a lease; Raft log for cluster metadata only; epochs durable on a quorum; failure always explicit | Waldo, VMS, LegoOS, Kubernetes |
| Applications | Native: Wasm components shipped with IR for re-translation. Legacy: a real Linux in a VM domain | IBM i TIMI, WSL2 |
| Drivers | virtio and NVMe native in user space; everything else through a Linux driver domain | HongMeng, Genode |
| Hardware | x86-64 and AArch64 KVM guests first, confidential-VM ready; RISC-V RVA23 in CI; CHERI as a future backend | Hardware landscape |
| Assurance | Frozen specs, AI-written code and proofs, mechanical acceptance gate, whole-system deterministic simulation | VeruSAGE, TigerBeetle |

### Kernel: a proved seL4-style core, instantiated once per core

**Object set.** The kernel would copy seL4's object model almost exactly:

- Untyped memory, retyped into all other objects;
- capability nodes, with a derivation tree for revocation;
- thread control blocks;
- MCS-style scheduling contexts (budget and period) that a client donates to a server over IPC;
- synchronous endpoints and asynchronous notifications;
- address-space and frame objects;
- IRQ handlers.

**What stays out of the kernel.** There is no kernel heap, no file system, no namespace and no driver except the timer and interrupt controller. This is the minimality that two decades of L4 work kept, and that seL4's authors say verification made more important, not less ([SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)).

**How it executes.** Every system call is finite and bounded. Long operations such as revocation are split into preemptible steps. The kernel runs on a single kernel stack, mostly non-preemptible, with explicit preemption points. The fastpath is written in Rust, not assembly; seL4's C fastpath reached 188 cycles on ARM11, about 10% better than the fastest IPC its authors had measured on any other kernel on that hardware ([SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)).

**One orthodoxy I would break from day one: page faults.** Following HongMeng, the user-level memory manager pre-allocates frame pools and pre-decides address ranges. The kernel maps anonymous faults directly from those pools and logs what it did. HongMeng cut fault latency 72%/33% this way while keeping policy in user space ([HongMeng](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)).

**Multicore is where I depart from seL4. I would run one kernel instance per core, with no writable state shared between instances.** Each instance is then exactly the verified uniprocessor kernel, so the proof carries over without a concurrency proof. Cross-core interaction becomes user-level shared-memory rings plus notification interrupts. A per-node monitor service keeps capability and address-space replicas consistent by message, as Barrelfish did ([Barrelfish](https://pdos.csail.mit.edu/6.828/2010/readings/barrelfish_sosp09.pdf)).

Three facts support this choice:

- The seL4 community has no verified SMP configuration, and a commercial effort has already planned a multikernel seL4 for hundreds of cores ([seL4 in use](https://sel4.systems/use.html)).
- HongMeng found that a single big kernel lock "is not scalable" at phone system-call rates ([HongMeng](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)).
- 2026 sockets carry **256 Zen 6 cores** (AMD Venice) ([Digital Citizen](https://www.digitalcitizen.life/amd-epyc-venice-launches-with-up-to-256-zen-6-cores-and-strong-agentic-ai-performance-claims/)), **288 E-cores across 12 compute chiplets** (Intel Clearwater Forest) ([Club386](https://www.club386.com/intel-xeon-6-clearwater-forest-server-cpus/)), and **192 Arm cores** (Graviton5) ([InfoQ](https://infoq.com/news/2026/06/aws-graviton5-ga/)).

A single socket is already a small distributed system, and Roscoe's complaint that OS research still models hardware as "essentially a multiprocessor VAX" applies directly ([Roscoe, OSDI 2021](https://www.usenix.org/conference/osdi21/presentation/fri-keynote)).

The cost is real. Message-based TLB shootdown was slower than IPIs at small core counts in Barrelfish, though it scaled better ([UW-Madison CS736](https://pages.cs.wisc.edu/~swift/classes/cs736-sp15/blog/2015/02/the_multikernel_a_new_os_archi.html)). My mitigation is an application model that rarely spreads one address space across many cores. If measurements say otherwise, the fallback is the "clustered multikernel" the L4 authors proposed: one instance per shared-cache cluster, behind a big lock ([SOSP 2013](https://sigops.org/s/conferences/sosp/2013/papers/p133-elphinstone.pdf)).

**Why not just use seL4?** If the goal were the fastest route to a trustworthy system, I would take seL4 unmodified: its AArch64 security proofs completed in August 2026 ([seL4 News 2026](https://sel4.systems/news/2026.html)). OSN's premise is an OS written by AI, though, and three things argue for a new kernel:

- OSN needs changes that would void seL4's proofs: per-core instances, checkpointable kernel state and the paging fast path.
- seL4's x86-64 configuration has only C-level functional correctness ([seL4 verified configurations](https://docs.sel4.systems/projects/sel4/verified-configurations.html)).
- seL4's kernel and proofs are GPLv2 ([Wikipedia: L4](https://en.wikipedia.org/wiki/L4_microkernel_family)), which does not fit OSN's license.

So I would write a new kernel to the same object model in Verus. seL4's published specification would serve as a design reference and as a differential-testing oracle, never as copied code.

### Objects: capabilities to typed, versioned interfaces

In OSN, "object" means three things at three layers, and all three are reached only through unforgeable handles.

**Kernel objects** are the dozen types above.

**Service objects** are what user-level servers export, described in an IDL. I would base it on WIT's type system: records, variants, resource handles, async, streams and futures. The point is to inherit the Component Model's language-neutral contract and its hindsight about COM, not to invent a new IDL ([Component Model](https://component-model.bytecodealliance.org/design/why-component-model.html)). A capability to a service object is an endpoint badge plus a rights mask. Within a node, the IDL compiler generates the stubs.

**Persistent objects** live in the store. Each is typed, carries a schema version, and is referenced by object ID plus offset.

Several rules hold across all three layers:

- **There is no global namespace in the kernel.** A namespace is itself an object handed to a component, as with Fuchsia handles and Plan 9's per-process namespaces.
- **There is no ambient authority anywhere.** Following Midori, reading the clock, generating randomness or opening a socket each requires a capability ([Duffy](http://joeduffyblog.com/2015/11/10/objects-as-secure-capabilities/)).
- **Imports are explicit, with no global registration.** This avoids COM's versioning failure, and it means the component graph can be checked statically. That is the Component Model's argument that one can prove business logic cannot reach a component holding personal data ([Component Model FAQ](https://component-model.bytecodealliance.org/reference/faq.html)).

I would keep two things from the image systems and Hubris:

- **A uniform introspection protocol.** Every service object answers a standard describe and inspect interface. That recovers Smalltalk's "every component presents itself for viewing" while keeping capability protection.
- **An out-of-band debugger built with the kernel**, like Hubris's Humility, which reads task state and coredumps without a console ([Biffle](https://cliffle.com/blog/on-hubris-and-humility/)). Cantrill's verdict that unikernels were "entirely undebuggable" is the failure this answers ([Cantrill](https://tritoncloud.io/blog/unikernels-are-unfit-for-production)).

**The failure model is fail-fast plus supervised restart.** A bug abandons the component, as in Midori ([Duffy](http://joeduffyblog.com/2016/02/07/the-error-model/)). A supervisor reinitializes it with a new generation number, as in Hubris, and callers get an explicit error, as with RedLeaf's proxies ([RedLeaf notes](https://pdos.csail.mit.edu/6.828/2024/lec/l-redleaf.txt)). Gray's finding that most production faults are transient Heisenbugs is why restart is the right default ([Gray summary](https://people.eecs.berkeley.edu/~fox/summaries/dependable/gray_stop.html)).

This error discipline also matters for distribution. **Every call already returns an error when its callee dies, so a remote failure is just another case of an error path that already exists.** That is the property that made Plan 9's network transparency at the file interface workable.

### Isolation: hardware between principals, language within them

**Between principals: hardware.** Principals are users, tenants, untrusted applications, and drivers of different origin. They are always separated by a hardware boundary: an address space today, MPK/PKS/POE domains where available, CHERI compartments when application-class silicon exists. Spectre settled this. When Cloudflare's isolates leaked in 2026, the fix was more hardware, not better language rules ([The Hacker News](https://thehackernews.com/2026/08/cloudflare-workers-spectre-attack-leaks.html)).

**Within one principal: a configuration choice.** For services that trust each other, isolation is decided at deployment, as HongMeng's isolation classes are. The same IDL interface can be generated three ways:

- as a cross-address-space endpoint call;
- as a protection-key domain switch;
- as a direct call between Rust components coalesced into one address space.

HongMeng's data shows the stakes. Coalescing its file system and memory manager, and then sharing one page cache between them, cut page-fault cost from 7,092 to 3,785 cycles, close to Linux's 3,432 ([HongMeng](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)).

**Placement rule.** High-frequency interactions go inside a trust domain. Low-frequency, high-value interactions cross hardware. The file system and page cache are coalesced from the start, because file-backed mapping makes them inseparable on hot paths.

### Persistence: a checkpointed object store with explicit commit

This is where I agree with the owner's instinct most strongly and with the usual implementation least.

**Where data lives.** The durable home is NVMe; DRAM, with CXL as a second tier, holds the working set. Storage is never transparently demand-paged on the hot path. Applications get asynchronous prefetch and pin calls, control over eviction (vmcache-style), and I/O errors returned as values rather than delivered as signals ([CIDR 2022](https://db.cs.cmu.edu/papers/2022/cidr2022-p13-crotty.pdf); [vmcache](https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/_my_direct_uploads/vmcache.pdf)).

**What a checkpoint captures.** The whole system's state is checkpointed incrementally, copy-on-write, on a target period of around 10 ms on NVMe; Aurora achieved that period on PCIe SSDs ([MemSnap](https://rcs.uwaterloo.ca/pubs/asplos24-memsnap.pdf)). The seL4 resource model makes this tractable. With no kernel heap, every kernel object lives in user-supplied Untyped memory, so the capability tree plus the memory it covers *is* the system state. EROS's design rules, "all state resides in pages and nodes" and "all kernel operations are atomic" ([EROS](https://www.cs.yale.edu/flint/cs428/doc/eros.pdf)), and TreeSLS's capability-tree checkpointing on a microkernel ([TreeSLS](https://ipads.se.sjtu.edu.cn/projects/treesls.html)) both show this works.

**Commit rules.** Three rules come straight from the record:

- **Every checkpoint passes an invariant checker before commit.** At least two committed generations are kept, and operators can roll back to the previous one. This is EROS's "lives forever" lesson.
- **Applications that need commit-level durability get a per-region atomic persist call**, so databases need no write-ahead log of their own. This is MemSnap's µCheckpoint, which delivered 5x SQLite throughput ([MemSnap](https://rcs.uwaterloo.ca/pubs/asplos24-memsnap.pdf)).
- **Externally visible output is held until the epoch that produced it is durable.** This covers network packets, device writes and user-visible output, as TreeSLS does. Channels that cannot tolerate the delay must be marked unsynchronized explicitly.

**What I would refuse to depend on.** OSN does not depend on byte-addressable persistent media. CXL-attached battery-backed memory can shorten the checkpoint path when present, but the NVMe path has to be correct without it. Optane and PMDK are the cautionary tale.

**Pointers and formats.** Persistent pointers are object-relative 64-bit references resolved through a per-object table, which lets objects move between hosts, memory tiers and storage ([Twizzler](https://www.usenix.org/system/files/atc20-bittman.pdf)). Object IDs are large (I would use 128 bits) and never reused while a reference to them exists on disk. The store's on-disk format is documented and exposed through a conventional file view, because closed formats hurt orthogonal persistence's adoption ([Dearle et al.](https://arxiv.org/abs/1006.3448)). IBM i had to add teraspace for POSIX anyway ([i5toolkit](https://i5toolkit.sourceforge.net/notes/page_sls_tera.html)).

**Evolution is designed in from day one** because it is the problem nobody has solved:

- Every persistent object carries a type and version.
- Upgrading a program that owns persisted state requires an explicit migration function, which is verified or at least tested differentially against the old reader. An old heap layout is never silently reinterpreted.
- Executables ship with a re-translatable intermediate form.

That last point is IBM i's lesson, and it is why I would make **Wasm components OSN's native application format**. The IR stays stored next to the ahead-of-time native code, so a CPU change means re-translation rather than recompilation from source. That is how TIMI carried IBM i from IMPI to PowerPC ([Wikipedia: IBM i](https://en.wikipedia.org/wiki/IBM_i)). A shared-nothing component whose state is its linear memory plus its handles is also the easiest possible unit to checkpoint and migrate.

That choice carries three risks. WASI is pre-1.0, threads are still a candidate feature, and nobody has published the cost of Component Model calls at OS-service rates ([WASI roadmap](https://wasi.dev/roadmap)). So it sits behind OSN's own IDL, and the system servers themselves are native Rust.

### Clustering: location-transparent names, explicit failure, quorum durability

**Clustering has to be in the kernel's object protocol from the first line**, and the reason is Sprite. Transparency that is not on the everyday path rots ([Douglis & Ousterhout](https://discmaster.textfiles.com/file/16861/Sprite%201984%20-%201993.iso/papers/proc-mig-status.ps/proc-mig-status.pdf)). In OSN, local is a degenerate case of remote. The ring-and-notification channel that connects two cores is the same protocol that connects two hosts, with different latency and failure parameters. Every test runs on a simulated multi-node cluster. CI migrates every object at least once. The protocol batches compound operations, such as multi-component walks and open-plus-read, because gVisor had to replace 9P's one-name-per-message chatter with LISAFS ([Google Cloud](https://cloud.google.com/blog/products/containers-kubernetes/gvisor-file-system-improvements-for-gke-and-serverless)).

**Remote references.** A capability can designate an object on another node. Locally it is a capability to a node "courier" service, which holds a leased reference to the remote object. Cross-node revocation is bounded by lease expiry. Invocations on a remote object return explicit errors for an unreachable owner or a lost lease. The cluster hides *where* an object lives, never *that* its owner died. This is the VMS lock manager's contract ([HPE OpenVMS docs](https://h41379.www4.hpe.com/doc/731final/4477/4477pro_003.html)) and Waldo's argument ([Waldo et al.](https://waldo.scholars.harvard.edu/publications/note-distributed-computing)), carried down to the capability layer.

**Ownership, not shared memory.** Each mutable object has exactly one owner node at a time, under a lease. Other nodes may cache immutable or read-only replicas freely. Ownership moves by checkpoint-and-transfer, and there is no distributed shared memory across failure domains. LegoOS's no-shared-writable-memory rule and its 1.34–1.68x penalty at 25% local memory both point here ([LegoOS summary](https://blog.acolyer.org/2018/10/22/legoos-a-disseminated-distributed-os-for-hardware-resource-disaggregation/)). Migration therefore becomes a by-product of persistence: the checkpoint *is* the migration format, rather than a separate subsystem that rots. Process migration in Sprite's sense, with a home node forwarding location-dependent calls, is deliberately absent.

**Consensus sits beside the kernel, in a small service.** Cluster-global state (membership, naming roots, placement, leases, configuration) lives in a Raft-replicated log run by a user-level service. That is where every production system keeps consensus. The data path never runs consensus; it runs ownership and leases.

**My strongest opinion here: durability means "on a quorum," not "on local disk."** Each node streams its checkpoint epochs to a configurable number of peers. Held-back output is released only when the epoch is durable on a quorum. When a lease expires, the metadata service reassigns ownership to a node holding the latest quorum-durable epoch. That generalizes Gray's transactions plus persistent process pairs ([Gray summary](https://people.eecs.berkeley.edu/~fox/summaries/dependable/gray_stop.html)) into one mechanism. The checkpoint epoch becomes the unit of crash consistency, replication, failover and migration all at once.

**What OSN takes over from Kubernetes.** Kubernetes re-implements cluster naming, identity and supervision above an OS that knows nothing of the cluster. OSN would absorb those functions:

- supervised, replicated component sets reconciled against a desired state held in the metadata log;
- label-style selectors as capability-filtered queries over the namespace;
- workload identity as a capability rather than an IP address;
- configuration and secrets as capability-distributed objects.

Borg's 180-character parsed job names and Kubernetes' IP-per-pod controversy are the naming and identity problems this answers ([Kubernetes blog](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)). Gray found administration caused 42% of outages, so operational simplicity is a reliability feature, not polish.

**Topology is a hierarchy: core, chiplet, node, CXL pod, and Ethernet or RDMA cluster.** Within a CXL pod of 8–16 hosts, which matches Pond's sweet spot ([Pond](https://arxiv.org/pdf/2203.00241)), shared memory carries message rings, read-mostly replicas and log buffers. It never holds the only copy of mutable state. Pod memory is fenced by leases, and OSN itself enforces per-process isolation, because CXL enforces only per-host permissions ([Space-Control](https://arxiv.org/html/2603.06951)). Devices that are themselves computers join as nodes. A BlueField-4 DPU carries 64 Arm cores ([Converge Digest](https://convergedigest.com/nvidia-launches-bluefield-4-dpu/)) and is a natural OSN node rather than a device behind a driver. FractOS showed that letting devices interact directly with capability-based security ran heterogeneous applications 47% faster ([FractOS](https://lsds.doc.ic.ac.uk/content/slashing-disaggregation-tax-heterogeneous-data-centers-fractos)).

### Language and assurance: Verus at the core, simulation everywhere

The kernel, the per-node monitor and the checkpoint manager's commit path are written in Rust and proved in Verus against frozen specifications. Verus has the best 2025–2026 AI proof results on real systems code and millisecond feedback. It also already has corpora to imitate: a verified page table, an allocator, the Atmosphere kernel, and IronKV ([VeruSAGE](https://arxiv.org/html/2512.18436v2)). Verified paths avoid procedural macros and `closed` spec abstractions, which VeruSAGE identified as the places where AI proof generation breaks down. Everything outside the proof boundary is safe Rust, with `unsafe` confined to an allowlisted framework. Asterinas showed that framework can be about 14% of a Linux-compatible Rust kernel ([Asterinas](https://arxiv.org/abs/2506.03876)), and Verus work on it has already found undefined behavior, deadlocks and overflows ([vostd](https://github.com/asterinas/vostd)).

The pipeline, not the language, is what makes this trustworthy.

**1. Specifications are the only fixed input.** They are Verus spec functions plus TLA+ or P models of every protocol: IPC and revocation, monitor replication, checkpoint commit, leases and membership. AWS's own practice uses this mix, adopting P because many engineers found TLA+ hard to learn ([Brooker & Desai, CACM 2025](https://cacm.acm.org/practice/systems-correctness-practices-at-amazon-web-services)). Specifications can be changed only through a separate, logged path that ends in owner review. Agents may *propose* spec fixes, since VeruSAGE's agent found five real ones, but no agent may approve its own.

**2. Agents write the code and the proofs, in separate roles.** Implementation agents write code and proof agents write proofs, against the frozen specs, in a verify-and-repair loop.

**3. A mechanical acceptance gate admits changes, and no model can modify it.** A change passes only if:

- the checker passes;
- there are zero `assume`, `admit`, `external_body` or `axiom` uses, and no `unsafe` outside the allowlist;
- a diff confirms `requires`, `ensures` and spec files are unchanged;
- the toolchain hash is pinned.

**4. Everything outside the proofs runs under a deterministic whole-system simulator.** Interrupts, device timing, scheduling, network partitions, disk errors and power cuts all come from one seeded source. Every failure becomes a seed-plus-commit artifact, and every fix ships with that replay.

**5. Adversarial review targets the assumption list.** Review goes to boot code, hardware and DMA models, the compiler, and specification adequacy, because seL4's own defect list shows bugs cluster there ([seL4 Proofs](https://sel4.systems/Verification/proofs.html)).

Cluster protocols get model checking and simulation before full proofs, because inductive invariants are where AI provers are weakest today. The Raft core is proved later, following the IronFleet pattern. The compiler stays a listed assumption until binary translation validation, as seL4 has, is affordable.

### Hardware and compatibility: virtio-first guest, Linux in a box

**First target.** Primary development targets x86-64 and AArch64 as KVM guests: QEMU for development, Firecracker-class microVMs for deployment. Firecracker's device model is just virtio-net, virtio-block, virtio-vsock, virtio-balloon, serial and a one-button keyboard controller, with boot under 125 ms ([AWS](https://aws.amazon.com/blogs/opensource/firecracker-open-source-secure-fast-microvm-serverless/)). That gives OSN real cores and real clusters without a driver backlog.

**Confidential VMs from the start.** The guest design is confidential-VM-ready from day one. Under SEV-SNP the host is trusted only for availability ([AMD](https://www.amd.com/content/dam/amd/en/documents/developer/lss-snp-attestation.pdf)), and a hostile hypervisor can "report fake devices, invalid memory locations" ([Decentriq](https://decentriq.com/article/swiss-cheese-to-cheddar-securing-amd-sev-snp-early-boot)). So every host-provided input is validated, and a small, measured, reproducible image becomes a selling point that a 10k-line proved kernel can actually deliver.

**Next devices.** NVMe comes next. Public-cloud NICs follow, because Google's third-generation and later machine series accept only gVNIC ([Google Cloud](https://docs.cloud.google.com/compute/docs/networking/using-gvnic)).

**Other architectures.** RISC-V RVA23 runs in CI under emulation from the start to keep the code honest. The real silicon is still 8-core boards and a 32-core development server ([OMG! Ubuntu](https://www.omgubuntu.co.uk/2026/02/spacemit-k3-rva23-ubuntu-26-04-lts/amp); [Futurum](https://futurumgroup.com/insights/sifive-bigsky-ships-the-first-risc-v-server-is-the-gpu-head-node-the-prize)), which cannot validate a many-core design. CHERI is a future backend for the compartment abstraction and is never assumed.

**Linux compatibility is a box, not an emulation layer.** On bare metal or self-managed KVM, OSN's VMM hosts a real Linux kernel as a domain. Where nested virtualization is unavailable, Linux runs as a sibling VM reached over the cluster transport. Either way, Linux applications get capability-mediated access to OSN services. That is the WSL2 lesson, where a real kernel replaced a translation layer and unpacked a tarball up to 20x faster ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/wsl/compare-versions)). A Starnix-style native personality can come later, once specific workloads justify it.

**Drivers beyond virtio and NVMe** come from a Linux driver domain, with native "twin" data-plane drivers only for proven hot devices, as HongMeng did. AI authorship does not change this calculus. Even if an agent could produce 700 drivers, the security data says they would be the buggiest code in the system ([Endor Labs](https://www.endorlabs.com/learn/agent-security-league-evaluating-the-security-of-ai-coded-software)). Reuse plus isolation wins.

## Verdict on the owner's concept: three pillars kept, each redefined, one added

The owner asked what I would choose independently. Honestly, I would arrive at all three of their pillars, but for different reasons and in different forms, and I would rank them differently: machine-checked trust first, clustering second, persistence third, the object model fourth.

**Why the microkernel.** AI authorship makes the case for a microkernel *stronger* than it was for human teams. Proof cost, the historical tax on small verified kernels, has collapsed. Meanwhile the risk of large unverified code written by an author with no accountability has grown.

**Why clustering from the start.** Hardware forced it. A 288-core socket is already a cluster, and Linux's SSI projects died partly because they were bolted on from outside the kernel ([LWN](https://lwn.net/Articles/241832)).

**Why persistence.** Checkpointing became cheap on 2026 storage, and quorum-durable epochs give clustering its failover for free.

| Owner's pillar | My verdict | What I would change | Deciding evidence |
|---|---|---|---|
| Object-oriented microkernel | Agree on the microkernel; redefine "object" | The kernel keeps about a dozen capability-addressed object types. Object orientation lives in typed, versioned IDL interfaces and handles, not in kernel class hierarchies or inheritance. | Choices and Spring died, while NT Ob, COM and WIT survived; seL4 minimality |
| Storage as virtual memory | Agree on a single-level object store; reject transparent demand paging as the data path | Verified incremental checkpoints, per-transaction commit, output held until durable, async prefetch and eviction control, NVMe home, no persistent-memory dependency | CIDR 2022 mmap study; EROS; Aurora, TreeSLS, MemSnap; Optane's collapse |
| Clustering built in | Agree strongly; reject SSI-style failure transparency | Location-transparent names with explicit failure, one owner per object under a lease, consensus only for metadata, durability defined as quorum | Sprite, openMosix, VMScluster, Waldo, Kubernetes |
| Not in the concept: machine-checked trust | Add, ranked first | Frozen specs, Verus proofs, a mechanical gate, deterministic simulation | VeruSAGE; AI code security data; Linux's human-sign-off policy |
| Not in the concept: compatibility | Add before first deployment | Linux domain and driver domain; native ABI emulation only later | WSL2, HongMeng, Redox drivers, HarmonyOS history |

**Where I would push back hardest: storage as virtual memory.** If "storage as virtual memory" means mapping the disk and letting the pager decide what is durable, the evidence is unambiguous that it fails. It fails on transactional safety, on I/O stalls, on error locality and on NVMe-era scalability ([CIDR 2022](https://db.cs.cmu.edu/papers/2022/cidr2022-p13-crotty.pdf)). Every transparent persistence system, from KeyKOS to PJama, eventually needed explicit escape hatches. The owner's goal (programs see one addressable world, and persistence is not a separate API) is achievable. It needs checkpoint and commit as the mechanism, with paging only as a cache.

**Where I agree but would sharpen the language: "object-oriented."** If it means kernel objects reached by capability, it is seL4. If it means class inheritance in the kernel, it is Choices, which no one ships.

## The tradeoffs I am accepting and the assumptions most likely to break

Every choice above has a price, and I would rather name it than discover it.

**Per-core kernel instances.** They trade shared-memory simplicity for verifiability and scaling. A multithreaded legacy application spanning 64 cores in one address space will pay for message-based address-space replication. That is one reason such applications belong in the Linux domain.

**The microkernel structure.** It will still pay HongMeng's taxes on `fork`, on page-cache coordination and on exec. HongMeng's fork ran 4x slower than Linux in LMbench ([HongMeng](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)). So OSN-native code gets `spawn`, never `fork`.

**Holding output until the epoch is durable on a quorum.** This adds one checkpoint period plus a replication round trip to the latency of every externally visible action. That is acceptable for durable services and wrong for a trading gateway. No published measurement quantifies the cost on modern hardware, so the escape hatch (explicit unsynchronized channels plus per-transaction commit) must be good, not an afterthought.

**Verification.** It slows feature velocity and pins OSN to verified configurations. seL4's proof matrix still lags its code by years, with AArch64 MCS proofs due in 2027 ([seL4 Roadmap](https://sel4.systems/roadmap.html)).

**Two serious alternatives I am rejecting.** The steelman for each is real.

- **Asterinas's Rust framekernel** gets Linux compatibility natively, performs "on par with Linux," and is being verified in Verus ([Asterinas](https://arxiv.org/abs/2506.03876)). But its kernel services share one fault domain, and building around the Linux ABI pulls toward re-implementing Linux, which is the WSL1 trap.
- **Building OSN entirely on seL4** gets proofs today but surrenders the kernel changes that make persistence and clustering native.

The assumptions most likely to break, ranked by how badly they would hurt:

| Rank | Assumption | Why it might be false | Earliest test |
|---|---|---|---|
| 1 | The specifications say what we mean | In an AI-written OS the spec is the only human-trusted input. No study measures how often reviewed kernel specs are proved but wrong. Bugs in verified systems sit in specs and shims ([Fonseca et al.](https://dl.acm.org/doi/10.1145/3064176.3064183)). | Executable specs differentially tested against seL4's behaviour and against Linux as an ABI oracle; track every agent-flagged spec issue |
| 2 | AI provers cover the remaining ~20% and keep up with code churn | Success on inductive invariants was 37% ([VeruSAGE](https://arxiv.org/html/2512.18436v2)). No published data on proof maintenance under churn. | Measure proof-repair rate per kernel change from the first month |
| 3 | Persistent state can be evolved across upgrades | Unsolved since PJama; no modern single-level store addresses it ([Atkinson & Jordan](https://www.research.ed.ac.uk/en/publications/issues-raised-by-three-years-of-developing-pjama-an-orthogonally-/)) | Upgrade a stateful service's schema in milestone 1, not later |
| 4 | Per-core kernels plus replication beat a shared kernel on 2026 sockets | Barrelfish's message-based shootdown was slower at small core counts; no 2026 measurement exists | Scaling curve on a 64+ vCPU guest at step 4 |
| 5 | Holding output until it is durable is tolerable | Not quantified for modern interactive or networked workloads | Measure p99 latency of a durable key-value service with and without held output |
| 6 | The checker, gate and toolchain are themselves trustworthy | Poisoned-benchmark attacks on coding agents exist ([arXiv 2609.17817](https://arxiv.org/pdf/2609.17817)) | Reproducible builds, pinned hashes, gate code outside any agent's write access |
| 7 | Someone will run it | Every new OS since 2000 that reached users had captive hardware and distribution; OSN has neither | Choose a narrow first role where OSN's pillars beat Linux plus Kubernetes plus etcd |

The last row deserves emphasis. Pike's standards trap and HongMeng's "compatible first" rule both say the novel core will be a minority of the eventual effort. OSN's realistic first role is narrow: **a self-healing substrate for durable, replicated services on small clusters of ordinary or confidential VMs.** That is exactly where a proved small TCB, quorum-durable checkpoints and built-in supervision replace several layers of Linux, Kubernetes and database write-ahead plumbing. Fuchsia's path, replacing Cast OS on one device class rather than Android everywhere, is the model ([Android Central](https://androidcentral.com/why-google-updating-first-generation-home-hubs-fuchsia)).

## First milestone: a three-node cluster that loses a node and nothing else

I would define the first milestone as one demonstration that exercises all four pillars at once. **Three QEMU/KVM virtual machines run one OSN cluster hosting a durable key-value service. Killing any one VM loses no committed write, and the service resumes on the survivors from the last quorum-durable epoch. Every component on the path runs on a proved kernel and has survived thousands of simulated seeds of the same failure.**

The build order is chosen so that each step's exit criterion is a machine-checkable artifact, and so that nothing is built before the harness that will judge it.

| Step | Build | Exit criterion |
|---|---|---|
| 0 | Spec repository (Verus kernel-object specs; TLA+/P models of IPC and revocation, checkpoint commit, leases and membership), the acceptance gate, a deterministic simulator skeleton, and CI on emulated x86-64, AArch64 and RISC-V | The gate rejects a planted `assume` and an edited `ensures`; the simulator replays a byte-identical trace from a seed |
| 1 | Uniprocessor kernel: Untyped/retype, capability nodes with revocation, endpoints, notifications, scheduling contexts, address spaces, policy-free fault pools | Verus proofs green with zero escape hatches; boots on QEMU x86-64 and AArch64; IPC call measured within about 2x of sel4bench on the same platform |
| 2 | Root task, supervisor and restart, user-level virtio console, block and net drivers, the IDL compiler, the introspection protocol, and a reserved channel for the later Linux domain | Any driver can be killed and restarted without a reboot, both in simulation and on QEMU |
| 3 | Checkpoint manager over the capability tree, NVMe/virtio-blk log, pre-commit invariant checker, two generations, per-transaction commit, held output | Simulated power cuts at every I/O step produce zero inconsistent commits; rollback to the previous generation works |
| 4 | Per-core kernel instances and the monitor replication protocol | The model checker finds no violation; a throughput scaling curve on a 64-vCPU guest is recorded |
| 5 | Same channel protocol across hosts; Raft metadata service; ownership leases; epochs durable on a quorum; failover | Simulated three-node runs with node kills, partitions and disk errors lose no committed data and never produce two owners of one object |
| 6 | The demonstration on three real VMs, plus a schema upgrade of the stored data | `kill -9` of a VM is survived end to end; the upgrade's migration function passes differential tests |

The order is deliberate:

- **Persistence comes before the cluster** because quorum durability is built from checkpoint epochs.
- **The multikernel comes before the network** because the cross-core channel *is* the cross-host channel, and testing it on one node first is cheaper.
- **The simulator and gate come before any kernel code** because in an AI-written project they are the only reviewer that never tires.
- **The schema upgrade is in the first milestone** precisely because evolution is the problem every persistent system deferred until it was fatal.

The Linux domain, NVMe and cloud NIC drivers, and the confidential-VM variant come immediately after the milestone. Step 2 reserves the hook for Linux so it is never bolted on.

## Conclusion

The research changes what "designing from first principles" means when the designer is an AI. Proof effort, the historical reason not to build small verified kernels, has fallen below the cost of reviewing the code by hand. A fluent author with no accountability, which is what an AI is, has made unverified code more dangerous. Both trends point the same way: toward a tiny proved kernel and toward architectures chosen for checkability before elegance. The owner's three pillars are not a set of features to integrate. Built this way, they collapse into one mechanism:

- the capability is the name;
- the checkpoint epoch is the unit of crash consistency, replication, failover and migration;
- the message channel is the transport from core to rack.

That unification, more than any single component, is the bet that distinguishes OSN from the systems it learns from.

One caveat about my own perspective is worth stating. I am trained on the literature cited here, so my design leans toward research consensus, and its novelty is the combination, not any single part. The constraint that will actually bind OSN is not compute or proof cost but the owner's capacity to review specifications. The project should be organized around making specs small, executable and differentially tested, because in an OS written entirely by AI they are the only text a human must trust.
