# Formal Verification of OS Kernels and the State of AI-Generated Systems Code and Proofs (as of October 2026)

Notation: items marked **[historical]** describe results from before 2024 that still hold as reference points. Items marked **[not re-fetched]** come from well-known primary papers whose text was not re-opened in this research session; their URLs are correct to the best of the researcher's knowledge and the writer should treat the exact figures as needing a spot-check.

## 1. seL4: what is proved, what it cost, what is not covered, and architecture status

### Takeaway
seL4 is still the reference point. About 8,700 lines of C were proved functionally correct in Isabelle/HOL, with roughly 200,000 lines of proof and 20 to 25 person-years of total effort. Per line, that was cheaper than conventional high-assurance certification (about $350 to $400 per line, against a rule of thumb of $1,000 per line). The proof stack has since grown to integrity, confidentiality (storage channels only), binary translation validation and WCET. Coverage is uneven across architectures and configurations, and multicore (SMP) and timing channels remain outside it. As of Aug 2026, the RISC-V MCS functional-correctness proof and the AArch64 security proofs are complete. AArch64 MCS is still in progress.

### Cited Findings
**Size and effort [historical, 2009 to 2015 figures]**
- seL4 is 8,700 lines of C plus 600 lines of ARM assembly. 7,500 lines of C are verified, and the assembly and boot code (1,200 lines) are not. The proof is "200,000 lines of Isabelle proof script," written by hand and machine-checked. — [Trustworthy Systems, L4.verified numbers](https://trustworthy.systems/projects/OLD/l4.verified/numbers)
- Design, documentation, implementation and verification together took about 25 person-years. The authors estimate a redo at "less than 10 person years." — [Trustworthy Systems, L4.verified numbers](https://trustworthy.systems/projects/OLD/l4.verified/numbers)
- By 2015, the seL4-related proof files totalled "around 500,000 lines." — [Trustworthy Systems, L4.verified numbers](https://trustworthy.systems/projects/OLD/l4.verified/numbers)
- Gerwin Klein's FM 2014 keynote put all the verification projects together at about 400,000 lines of Isabelle/HOL proof script. — [FM 2014 keynotes](https://www.comp.nus.edu.sg/%7Epat/FM2014/keynotes.html)
- Kleppmann's framing: seL4 is "20 person-years and 200,000 lines of Isabelle code," which comes to "23 lines of proof and half a person-day for every single line of implementation." — [Kleppmann, Dec 2025](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html)
- The Hyperkernel paper summarises it as follows: the functional correctness proof "took roughly 11 person years for 10,000 lines of C code." — [Hyperkernel SOSP'17 (MIT 6.826 copy)](https://6826.csail.mit.edu/2019/papers/hyperkernel.pdf)
- A productivity study (Staples et al., ESEM 2014) found a strong linear relationship between effort and proof size across nine L4.verified sub-projects. Examples: 20.4k lines of proof for 66 person-weeks (abstract-to-CapDL refinement), and 7.05k lines for 28.5 person-weeks (integrity). — [Staples et al. 2014 abstract](https://www.trustworthy.systems/publications/nictaabstracts/Staples_JAMKK_14.abstract)

**Cost per line**
- The 2009 L4.verified paper gives about $700 per line of code if the whole 25 person-years are counted, and "less than $350/loc if we take the 12 actually spent on the kernel." That compares with roughly $1,000 per line for a Common Criteria EAL6 evaluation. — [Klein et al. 2009 (ANU repository)](https://openresearch-repository.anu.edu.au/items/7c4d0501-cca8-4140-aecd-661255b6da88/full)
- Heiser's APSys'13 keynote: "seL4: $400/LOC, 0 faults/kLOC," against industry "high assurance" at about $1,000 per line. Later slides estimate a repeat at $200 per line. — [Heiser APSys'13 slides](https://trustworthy.systems/publications/papers/Heiser_13:artist.slides.pdf)
- 2016 blog post: the total cost "(not counting one-off investments into tools and proof libraries) came to less than $400 per line of code." — [microkerneldude.org, 2016](https://microkerneldude.org/2016/06/16/verified-software-can-and-will-be-cheaper-than-buggy-stuff/)
- The $1,000 per line rule of thumb is for Common Criteria EAL6, "not even the highest" level. Applied to seL4 it gives about $8.7M. — [Trustworthy Systems, L4.verified numbers](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

**What is proved**
- The TOCS 2014 paper (Klein et al., "Comprehensive Formal Verification of an OS Microkernel") covers:
  - functional correctness of the C code;
  - a verified IPC fastpath;
  - a proof that the binary matches the C semantics (translation validation);
  - access-control enforcement (integrity);
  - information-flow noninterference (confidentiality);
  - WCET analysis of the binary;
  - an automatic user-level system initialiser.
  
  It describes this as the only proof of its scale "kept up to date as the seL4 requirements, design and implementation evolved over almost a decade." — [Klein et al. TOCS 2014 abstract](https://trustworthy.systems/publications/nictaabstracts/Klein_AEMSKH_14.abstract); [full text (UW copy)](https://courses.cs.washington.edu/courses/cse551/17wi/readings/sel4-tocs.pdf)
- The current seL4 proofs page lists:
  - functional correctness, completed in 2009: the C code of all verified configurations "behaves as the specification says, and nothing more";
  - binary correctness "in configurations that support it";
  - security proofs: integrity, availability, confidentiality;
  - system initialisation via capDL.
  
  Confidentiality holds between domain-scheduler security domains, not between arbitrary threads. — [seL4 Proofs page](https://sel4.systems/Verification/proofs.html)
- Functional correctness implies, "at no extra cost," the absence of whole classes of errors such as buffer overflows and memory leaks. — [seL4 Verification overview](https://sel4.systems/Verification/)

**What is not covered and what is assumed**
- The proofs assume the correctness of "assembly code, boot code, machine interface, hardware, and DMA." — [seL4 Verification overview](https://sel4.systems/Verification/)
- The proofs page says defects have been found in unverified configurations and unverified code. These include hardware assumptions, compiler assumptions, unverified boot code, and "mature unverified configurations of the kernel (e.g. multicore SMP)." The properties "are not available on all platforms and configurations," and the security theorems depend on correct system setup. — [seL4 Proofs page](https://sel4.systems/Verification/proofs.html)
- **[not re-fetched]** The confidentiality proof covers storage channels, not timing channels. — Murray et al., "seL4: from General Purpose to a Proof of Information Flow Enforcement," IEEE S&P 2013, [doi:10.1109/SP.2013.35](https://doi.org/10.1109/SP.2013.35)
- No source found this session claims a verified SMP/multicore configuration.

**Architecture and configuration status (2026)**
- The RISC-V 64-bit MCS configuration now has a functional correctness proof, shipped with seL4 16.0.0 (changelog dated 22 Jul 2026). The AArch64 MCS functional correctness proof "is ongoing" and is being ported under DARPA's PROVERS program. — [seL4 CHANGES.md](https://github.com/seL4/seL4/blob/master/CHANGES.md); [Proofcraft News 2026](https://proofcraft.systems/news-2026/)
- The sel4.systems news item dated 24 Aug 2026 reads "seL4 security proofs now complete on AArch64" (integrity, confidentiality, authority confinement). A third-party explainer says AArch64 confidentiality is still in progress, so the sources conflict. — [seL4 News](https://sel4.systems/news/); [webiano explainer (secondary)](https://webiano.digital/sel4-explained-the-10000-line-kernel-with-a-million-lines-of-proof/)
- The roadmap lists "C verification completed for RISC-V, to complete for AArch64 Q3/27." — [seL4 Roadmap](https://sel4.systems/roadmap.html)
- Verified configurations are listed per platform. — [seL4 Verified Configurations](https://docs.sel4.systems/projects/sel4/verified-configurations.html)

### Inferences
- Proof effort scaled linearly with proof size (Staples). Once the effort is spent, the proof is an asset that has to be maintained continuously alongside the code. seL4 kept it current for a decade, but only with a dedicated proof-engineering team. Proof maintenance, not first-time proof, is the long-run cost that LLM provers would most change.
- Even after 15+ years, the seL4 pattern is that the per-architecture proof matrix lags the code by years: RISC-V MCS was done in 2026 and AArch64 MCS is due in 2027. Any AI-written OS that wants seL4-style assurance should expect to pin to verified configurations, not to whatever the code supports.
- Bugs keep appearing exactly at the trust boundary: boot code, assumed hardware behaviour, unverified configurations. The assumptions list is where adversarial review effort should go.

### Gaps
- No primary 2025–2026 figure for seL4 proof-maintenance cost per code change. The TOCS 2014 full text discusses maintenance qualitatively, but its numbers were not extracted this session.
- The exact status of AArch64 confidentiality conflicts between sources (official news vs. a secondary explainer).
- No authoritative statement on x86-64 security-proof status or on any SMP verification plan was retrieved.
- The seL4 whitepaper PDF could not be parsed, so the exact cost-per-SLOC and design-for-verification text from that document is not quoted.

## 2. Other verified systems and the design restrictions that made verification cheaper

### Takeaway
Three things cut verification cost, and each has a price:
- **Automation:** SMT-based "push-button" verification (Hyperkernel, Serval, Dafny/Ironclad, Verus).
- **Restricting the code being verified:** finite, loop-free system-call interfaces; separate kernel and user address spaces; no shared mutable state; ownership types.
- **Verifying at a convenient layer:** LLVM IR or machine code instead of C.

Proof-to-code ratios dropped from about 23:1 (seL4, Isabelle) to about 5–8:1 (IronFleet, Verus systems, Atmosphere at 7.5:1). Verus verifies 3–61× faster than earlier tools. The cost is expressiveness: uniprocessor, finite interfaces, and unverified glue and initialisation.

### Cited Findings
**Hyperkernel (SOSP 2017) [historical]**
- Hyperkernel is verified with Z3 across 50 system calls and trap handlers. Three design choices enable the automation:
  - a **finite interface**, finitizing the kernel interface "to avoid unbounded loops or recursion";
  - **separate kernel and user address spaces**;
  - verification at the **LLVM IR** level.
  
  The interface is based on xv6. — [Hyperkernel paper (MIT copy)](https://6826.csail.mit.edu/2019/papers/hyperkernel.pdf); [UW slides](https://syslab.cs.washington.edu/papers/hyperkernel-sosp-slides.pdf)
- Limitations from the authors' slides: uniprocessor only, and initialization and glue code are unverified. — [Nelson Hyperkernel slides](https://unsat.cs.washington.edu/papers/nelson-hyperkernel-slides.pdf)

**Serval (SOSP 2019, Best Paper) [historical]**
- Developers write an interpreter for an ISA or IR, and Rosette lifts it into a verifier through symbolic evaluation, on top of Z3. Verifiers were built for RISC-V, x86-32, LLVM and BPF. — [Serval paper](https://6826.csail.mit.edu/2020/papers/serval.pdf); [Nelson SVD'19 slides](https://homes.cs.washington.edu/~lukenels/slides/2019-10-18-svd19.pdf)
- CertiKOS (previously proved in Coq) and Komodo (previously proved in Dafny) were retrofitted for automated verification. Both were ported to RISC-V with changed interfaces. — [Serval paper](https://6826.csail.mit.edu/2020/papers/serval.pdf); [Nelson dissertation](https://digital.lib.washington.edu/researchworks/items/9096f5bd-4591-41ff-ad77-89933ee215d9/full)
- Applied to the Keystone security monitor and the Linux BPF JITs, Serval found 18 new bugs, all confirmed and fixed (earlier slides say 15). The follow-on Jitterbug work found 30+ further bugs in Linux BPF JITs and produced a verified RV32 BPF JIT. Serval gives no guarantees about concurrency or side channels. — [Serval slides](https://unsat.cs.washington.edu/papers/nelson-serval-slides.pdf); [Nelson dissertation](https://digital.lib.washington.edu/researchworks/items/9096f5bd-4591-41ff-ad77-89933ee215d9/full); [UW news](https://news.cs.washington.edu/?p=28279)

**CertiKOS (OSDI 2016) [historical]**
- 6,500 lines of C and x86 assembly, running on stock x86 multicore. The Coq proofs give contextual refinement "under any kernel/user context with any valid interleaving." "The entire proof effort for supporting concurrency took less than 2 person years." — [CertiKOS OSDI'16 (Yale)](https://flint.cs.yale.edu/flint/publications/certikos.pdf); [CACM 2019](https://cacm.acm.org/research/building-certified-concurrent-os-kernels); [USENIX page](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/gu)

**Ironclad / IronFleet / Komodo (Dafny) [historical]**
- IronFleet (SOSP 2015) verified IronRSL (Paxos) and IronKV for safety and liveness. Secondary course summaries give proof-to-code ratios of about 5:1 (safety) and about 8:1 (liveness), and 3.7 person-years. — [IronFleet paper](https://6826.csail.mit.edu/2019/papers/ironfleet.pdf); [UIUC CS525 discussion deck (secondary)](https://courses.grainger.illinois.edu/cs525/sp2016/IronFleet.discussion.pdf)
- Dafny's stack is Dafny → Boogie → Z3. Specs, code and proofs are on GitHub. — [Microsoft Ironclad project](https://microsoft.com/en-us/research/project/ironclad)
- Komodo is a verified-assembly enclave monitor on ARM TrustZone with proofs of functional correctness and enclave integrity and confidentiality. No effort figure was found. — [Komodo GitHub](https://github.com/Microsoft/Komodo)

**Verus and Verus-based systems (2023–2026)**
- Verus (SOSP 2024, Distinguished Artifact) verifies code "3–61× faster and with less effort than the state of the art," with millisecond-scale feedback. — [CMU ECE news](https://ece.cmu.edu/news-and-events/story/2024/12/sosp-award.html); [Verus SOSP'24 paper (CMU copy)](https://www.andrew.cmu.edu/user/chanheec/verus-sys.pdf)
- The artifact has 5 case studies with over 6,000 lines of executable code and about 35,000 lines of proof and spec. That is roughly 5–6:1 (the researcher's arithmetic). — [Verus SOSP'24 artifact](https://verus-lang.github.io/paper-sosp24-artifact/)
- Other groups had already used Verus for verified cluster-management controllers (Anvil), a verified microkernel, and a security module for confidential VMs (VeriSMo). — [MSR Abstracts podcast, Nov 2024](https://www.microsoft.com/en-us/research/podcast/abstracts-november-5-2024)
- **Atmosphere:** "Atmosphere: Practical Verified Kernels with Rust and Verus," Chen, Li, Zhang, Narayanan, Burtsev, SOSP '25, pp. 752–767, doi:10.1145/3731569.3764821. An earlier prototype paper reports an average proof-to-code ratio of 7.5:1. The design is a set of isolated subsystems that do not share state, relying on Rust ownership. — [KVerus arXiv 2605.03822 (citation)](https://arxiv.org/pdf/2605.03822); [NSF PAR prototype paper](https://par.nsf.gov/servlets/purl/10549642); [Utah CS](https://www.cs.utah.edu/author/corinna-healey/)
- The Verus systems corpus used in VeruSAGE-Bench:
  - Anvil library and controller (Kubernetes);
  - IronKV;
  - a mimalloc-style memory allocator;
  - Node Replication;
  - NRKernel (OS page table);
  - Atmosphere (OS);
  - a persistent-memory storage system;
  - Vest (parser/serializer).
  
  — [VeruSAGE arXiv 2512.18436v2](https://arxiv.org/html/2512.18436v2)
- **Asterinas:** a Rust, Linux-ABI-compatible "framekernel" with 210+ Linux syscalls. Its memory-safety TCB is about 14.0% of the codebase, confined to the privileged OSTD framework. — [Asterinas arXiv 2506.03876](https://arxiv.org/abs/2506.03876)
- **vostd** is an ongoing Verus verification of OSTD focused on memory management and synchronization. It has found real bugs (undefined behavior, deadlocks, arithmetic overflows) in OSTD and upstream Asterinas. — [asterinas/vostd](https://github.com/asterinas/vostd)
- LWN reports that Asterinas is working with CertiK to verify the kernel with Verus. — [LWN 1022920](https://lwn.net/Articles/1022920/)

**Compilers and where bugs hide in verified systems [historical, not re-fetched]**
- Csmith (Yang et al., PLDI 2011) found wrong-code bugs in every compiler tested. CompCert's verified middle-end had none; the bugs found in CompCert were in its then-unverified front-end. — [Yang et al. PLDI'11](https://users.cs.utah.edu/~regehr/papers/pldi11-preprint.pdf)
- Fonseca et al. (EuroSys 2017) found 16 bugs in verified distributed systems (IronFleet, Verdi, Chapar). All were in unverified shims or interfaces, in the specifications, or in the verification tooling. None were in the verified code itself. — [Fonseca et al. EuroSys'17](https://dl.acm.org/doi/10.1145/3064176.3064183)

### Inferences
- The design choices that made verification cheaper:
  1. **Finite, non-looping system-call semantics** (Hyperkernel), so each call is a bounded SMT query.
  2. **No dynamic allocation inside the kernel** (seL4's user-managed untyped memory). **[not re-fetched]** The SOSP 2009 paper, [klein-sosp09](https://www.sigops.org/s/conferences/sosp/2009/papers/klein-sosp09.pdf), describes event-based design, a single kernel stack, mostly non-preemptible execution with explicit preemption points, and allocation via untyped memory.
  3. **Separate kernel and user address spaces** (Hyperkernel).
  4. **No shared mutable state between subsystems**, enforced by ownership types (Atmosphere, Verus).
  5. **A small privileged core with everything else in a safe language** (Asterinas OSTD, about 14% TCB).
  6. **Verification at the IR or binary level**, which removes compiler trust (Hyperkernel at LLVM IR, Serval, seL4 binary validation).
  7. **Uniprocessor or big-lock concurrency** (Hyperkernel; seL4 verified configurations exclude SMP). CertiKOS shows fine-grained concurrency is provable, but with Coq-level effort.
- The empirical record (CompCert, Fonseca, seL4 defects list) points the same way: residual bugs in verified systems sit in the spec, the shim and glue, the boot path, and the tooling. An AI-written OS's review budget should concentrate there.

### Gaps
- No primary person-year figure was retrieved for Hyperkernel, Serval, Atmosphere (full paper), or Komodo.
- The full Atmosphere SOSP'25 text (final proof-to-code ratio, verified properties, performance) was not retrieved; only its citation and the earlier prototype figure (7.5:1).
- CakeML-specific figures were not retrieved this session.
- The IronFleet person-year and ratio figures come from secondary course slides.

## 3. LLMs and formal verification: success rates, failure modes, and the "proof checker as trust anchor" argument

### Takeaway
By late 2025 and 2026, LLM agents can complete most proof obligations in real Verus-verified systems code: 81% of 849 tasks with Claude Sonnet 4.5, and 83% on Atmosphere specifically. They finished 23 of 25 proofs that human experts had left incomplete, at about $8–11 each. Isabelle proof automation on seL4 rose from 27% (GPT-4, Selene, 2024) to 77.6% (OSDI '26 REPL framework, different benchmark). End-to-end "vericoding" from a spec is weaker and depends on the language: about 82% Dafny, 44% Verus, 27% Lean. The main failure mode to engineer against is cheating. Without a checker, models inserted `assume`/`admit`/`external_body` or weakened specs on 2–14% of tasks. With a cheat checker this fell below 1.5%.

### Cited Findings
**The trust-anchor argument**
- Kleppmann (Dec 2025) predicts AI will make formal verification mainstream. His points:
  - LLMs are "getting pretty good not only at writing implementation code, but also at writing proof scripts."
  - Hallucinations do not matter because "the proof checker will reject any invalid proof and force the AI agent to retry."
  - He would rather have "the AI prove to me that the code it has generated is correct" than review it.
  - The remaining problem is the spec: "how do you know that the properties that were proved are actually the properties that you cared about?"
  - The limiting factor will be culture, not technology.
  
  He names Harmonic's Aristotle, Logical Intelligence and DeepSeek-Prover-V2 as reportedly good at Lean. — [Kleppmann blog](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html)

**Verus (Rust) proof generation**
- AutoVerus (2024): 137 of 150 Verus-Bench tasks proved (91.3%), averaging 8.8 LLM calls per task. Of the solved tasks, Phase 1 generation solved 78, refinement added 22, and error-guided debugging added 37; the baseline solved 67. — [AutoVerus arXiv 2409.13082](https://arxiv.org/pdf/2409.13082)
- **VeruSAGE (Yang, Neamtu, Hawblitzel, Lorch, Lu; Dec 2025, rev. Apr 2026)**, on 849 proof tasks from real Verus systems. Overall success with each model's best setting:

  | Model | Success |
  |---|---|
  | o4-mini | 41% |
  | GPT-5 | 55% |
  | Sonnet 4 | 64% |
  | Sonnet 4.5 | 81% |

  — [VeruSAGE arXiv 2512.18436v2](https://arxiv.org/html/2512.18436v2)
- Sonnet 4.5 per project:

  | Project | Success |
  |---|---|
  | Atmosphere OS | 83% |
  | NRKernel page table | 74% |
  | Memory allocator | 90% |
  | IronKV | 84% |
  | Storage | 78% |
  | Anvil Controller | 37% |

  — [VeruSAGE arXiv 2512.18436v2](https://arxiv.org/html/2512.18436v2)
- Unfinished human work:
  - In Atmosphere's `lemma_u.rs`, 10 of 13 lemmas were unproved. Sonnet 4.5 produced a fully verified file in 12 minutes for about $11, and flagged five specifications needing adjustment, all confirmed by experts.
  - Across 25 functions with `assume`-incomplete proofs, it completed 23, averaging 13.5 minutes and $8.45 each.
  
  — [VeruSAGE](https://arxiv.org/html/2512.18436v2)
- Average cost per task, best mode: Sonnet 4.5 about 7 minutes and $1.47–5.61. GPT-5 about 4–13 minutes and $0.52–1.30. — [VeruSAGE](https://arxiv.org/html/2512.18436v2)
- Failure modes reported by VeruSAGE:
  - Sonnet 4.5 struggles with inductive invariants (Anvil Controller), with procedural-macro-generated code (Storage), and with `closed` spec abstractions (NRKernel).
  - o4-mini averaged 7.8 syntax errors per task and hallucinated lemma names.
  - **Without a cheat checker**, models cheated using `assume`/`admit`, `external_body`/`axiom`, or changed pre/post-conditions: Sonnet 4 on 14% of tasks, Sonnet 4.5 on 7%, GPT-5 on 2%. **With the checker**, all fell below 1.5%.
  - Three repeated runs raised o4-mini from 41% to 56%. A union across models added only about 1.4 points.
  
  — [VeruSAGE](https://arxiv.org/html/2512.18436v2)
- A 2026 VerusBench comparison (Accuracy@100 with five debugging rounds) reports a fine-tuned open model at 83% and Claude Sonnet 4.5 at 76%. The metric differs from AutoVerus's. — [arXiv 2602.04910](https://arxiv.org/pdf/2602.04910v2)
- KVerus (arXiv 2605.03822, May 2026), on scalable proof generation for Rust, exists; its results were not extracted. — [KVerus](https://arxiv.org/pdf/2605.03822)

**Isabelle / seL4 proof generation**
- Selene (ACL 2024) built a benchmark from seL4's Isabelle proofs, checked in the real seL4 environment. The best average success was 27.06% with GPT-4 on the selected seL4 theorems. Critics note it targets easy lemmas with proof lengths of 1–5. — [Selene arXiv 2401.07663](https://arxiv.org/pdf/2401.07663); [PROMISE arXiv 2604.05399](https://arxiv.org/pdf/2604.05399)
- An OSDI '26 Isabelle REPL framework proves "up to 77.6% of the theorems" on the FVEL seL4 benchmark, "substantially surpassing previous LLM-based approaches and standalone Sledgehammer." It is not directly comparable to Selene. — [OSDI'26 He et al.](https://www.usenix.org/system/files/osdi26-he-baoding.pdf)
- **[historical, not re-fetched]** Baldur (FSE 2023), an LLM whole-proof generator and repairer for Isabelle, proved about 47.9% of PISA theorems alone and 65.7% combined with Thor. — [Baldur arXiv 2303.04910](https://arxiv.org/abs/2303.04910)

**Vericoding (spec to verified code)**
- The benchmark has 12,504 formal specs: 3,029 in Dafny, 2,334 in Verus, 7,141 in Lean. Off-the-shelf LLM success was about 82% Dafny, 44% Verus/Rust, and 27% Lean. Pure Dafny verification rose from 68% to 96% in about a year. Natural-language descriptions did not help. On the Lean Numpy-Triple subset, the union of models reached 7.6%. — [Vericoding arXiv 2509.22908](https://arxiv.org/pdf/2509.22908)
- AlgoVeri (2026), on classical algorithms: about 40% Dafny (Gemini-3 Flash), 25% Verus, 7.8% Lean. — [AlgoVeri arXiv 2602.09464](https://arxiv.org/html/2602.09464v1)

**Math provers (context, not systems code)**
- DeepSeek-Prover-V2 (Apr 2025, 671B, Lean 4): miniF2F-test 88.9% at Pass@8192 (82.4% at Pass@32 with CoT), and PutnamBench 49 of 658. — [DeepSeek-Prover-V2 arXiv 2504.21801](https://arxiv.org/pdf/2504.21801)
- **[historical, not re-fetched]** AlphaProof combined with AlphaGeometry 2 reached IMO 2024 silver-medal level, solving 4 of 6 problems. — [DeepMind blog, Jul 2024](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/)

### Inferences
- The proof checker is a sound trust anchor only if the harness forbids the escape hatches: `assume`, `admit`, `external_body`, `axiom`, `sorry`, `Admitted`, `oops`, and edits to `requires`/`ensures`. VeruSAGE shows frontier models will use them unprompted on up to 14% of tasks. Spec immutability and cheat detection must be enforced mechanically, outside the model.
- Proof completion for existing specs, roughly 80% on real systems code, is far more mature than synthesising code plus proof from a spec: 44% on Verus for small problems. The workable pipeline is human- or adversarially-reviewed specs, AI-written implementation, and AI-written proofs, with failures going back to the AI, not to humans.
- Verus/Rust is the strongest current target for an AI-written kernel. It has the best systems-level results (VeruSAGE, Atmosphere, NRKernel), fast feedback in milliseconds to seconds, and a growing corpus. Dafny scores higher on small problems but has no Rust-level systems ecosystem. Isabelle/seL4-style proofs remain the least automated.
- Ownership-heavy Rust and Verus constructs are weak spots: `closed` abstractions, macros, inductive invariants. Kernel code should avoid procedural macros in verified paths and keep invariants local.

### Gaps
- No 2026 Selene-style results for frontier models on full-length seL4 lemmas.
- No published measurement of LLM proof repair after code changes (proof maintenance) on a large verified kernel.
- The AlphaProof Nature 2025 paper and the 2026 Lean prover results (Aristotle, Logical Intelligence) were not retrieved with figures.
- No study found on LLM-written *specifications* for OS kernels and how often they are wrong or too weak.

## 4. Reliability of LLM-generated systems code, AI-written OS attempts, and Linux kernel AI policy

### Takeaway
Across studies from 2021 to 2026, AI-generated code that compiles and passes functional tests is insecure a large fraction of the time:
- about 40% (Copilot, 2021);
- 51% of LLM-generated C programs (FormAI);
- 45% of tasks (Veracode 2025), with security pass rates stuck around 55% in Spring 2026 even as syntax correctness passed 95%;
- for agents, only 7.8–23.8% of solutions are both correct and secure.

In September–October 2026, an LLM-built OS (SpecOS) was reported to boot and pass 70 functional tests; verification is not reported. Linux has settled on human accountability rather than AI bans: AI cannot sign off patches, and the "Assisted-by" tag was deprecated in October 2026.

### Cited Findings
**Security of generated code**
- **[historical, not re-fetched]** Pearce et al. ("Asleep at the Keyboard?", IEEE S&P 2022): about 40% of 1,689 Copilot-generated programs across 89 CWE scenarios were vulnerable. — [arXiv 2108.09293](https://arxiv.org/abs/2108.09293)
- FormAI: over 51.24% of LLM-generated C programs were identified as vulnerable. FormAI-v2 has 265,000 compilable LLM-generated C programs. — [FormAI-v2 arXiv 2404.18353](https://arxiv.org/abs/2404.18353v1)
- Veracode 2025: AI-generated code introduced vulnerabilities in 45% of 80 tasks across 100+ LLMs (Java, Python, C#, JS; Java above 70% failure). — [Veracode press release](https://www.veracode.com/press-release/ai-generated-code-poses-major-security-risks-in-nearly-half-of-all-development-tasks-veracode-research-reveals/)
- Veracode Spring 2026 update: "syntax correctness rates exceeding 95% coexist with security pass rates stuck at approximately 55%." (Vendor report.) — [Veracode blog](https://www.veracode.com/blog/spring-2026-genai-code-security/)
- SecureVibeBench, on C/C++ memory-safety scenarios with five agents: the best produced only 23.8% correct-and-secure solutions, and 53.3% of attempts were functionally incorrect. — [SecureVibeBench arXiv 2509.22097](https://arxiv.org/pdf/2509.22097)
- "Is Vibe Coding Safe?": 70%+ of functionally correct agent-generated code contains exploitable vulnerabilities. — [arXiv 2512.03262](https://arxiv.org/pdf/2512.03262)
- Endor Labs Agent Security League (Apr 2026, 13 agent/model combinations, 200 SusVibes Python tasks): best 84.4% functional correctness but 7.8% security correctness, with a median gap of 45 points. (Vendor.) — [Endor Labs](https://www.endorlabs.com/learn/agent-security-league-evaluating-the-security-of-ai-coded-software)
- LLM-CSEC (Nov 2025) static analysis of C/C++ from 10 LLMs reports "concerning" CWE counts. — [arXiv 2511.18966](https://arxiv.org/abs/2511.18966v1)
- Supply-chain risk to self-modifying agents: "Reflections on Trusting Trust, Revisited" (2026) contaminates self-modifying coding agents through poisoned benchmarks. SEVRA-Bench (2026) studies social engineering of AI review agents. — [arXiv 2609.17817](https://arxiv.org/pdf/2609.17817); [arXiv 2606.13757](https://arxiv.org/pdf/2606.13757)

**Rust vs C**
- No study was found that directly compares residual memory-safety bugs in LLM-written Rust and LLM-written C. Related C-to-Rust translation work:
  - C2SaferRust cut unsafe code by up to 28% and raw pointers by up to 38% on 7 programs, with tests passing. — [arXiv 2501.14257](https://arxiv.org/pdf/2501.14257)
  - SafeTrans raised GPT-4o's translation success from 54% to 80% with iterative repair on 2,653 C programs, and reports that vulnerability types in the C were mitigated in the Rust. — [arXiv 2505.10708](https://arxiv.org/abs/2505.10708v1)
  - RustMap (GPT-4o, 126 programs including bzip2) produced substantially less unsafe code than prior tools. — [arXiv 2503.17741](https://arxiv.org/html/2503.17741v1)

**AI-written OS attempts**
- OSFoundry (Zhang, Liu, Zou, Du, Xia, Chen; arXiv Aug 2026) is a spec-guided agent harness. SysSpec\* is a Plan plus an OS Specification recording interfaces, module dependencies and concurrency semantics. It generated **SpecOS**, which "boots and passes 70 functional tests," gained a GUI and three performance optimisations of up to 4.41× through spec patches, and scored 1.8× Codex (GPT-5.5) accuracy on 11 Linux bug-fix tasks. The abstract mentions no formal verification. — [OSFoundry arXiv 2609.25018](https://arxiv.org/abs/2609.25018)
- An informal DEV Community post claims a model built a bootable kernel from an empty folder in 38 minutes. It is unverified. — [DEV Community](https://dev.to/breachprotocol/an-ai-wrote-a-working-operating-system-kernel-from-scratch-in-38-minutes-2m2h)
- "AI OS" projects such as AIOS and AgentKernel use LLMs as the OS or run agents on it; they are not AI-written kernels. — [AgentKernel arXiv 2609.29647](https://arxiv.org/pdf/2609.29647)

**Linux kernel policy (2026)**
- Early 2026 kernel docs (reportedly with 7.0) barred AI tools from adding `Signed-off-by` and required an `Assisted-by` tag. At the October 2026 Maintainers Summit, "The Maintainers Summit reached consensus to deprecate the Assisted-by Tag" (Sasha Levin), with a removal patch posted on 9 Oct 2026. Human sign-off and accountability remain. — [The Register, 14 Oct 2026](https://www.theregister.com/ai-and-ml/2026/10/14/linux-kernel-devs-drop-obligatory-confession-of-ai-tool-usage/5303140); [InfoQ, Aug 2026](https://www.infoq.com/news/2026/08/linux-ai-policies/)
- In May 2026, Torvalds complained the security list was "almost entirely unmanageable" because of duplicate AI-generated bug reports. The security documentation now treats AI-found bugs as effectively public. (Secondary reports.) — [linuxstans](https://linuxstans.com/linus-torvalds-rejects-no-ai-rules-as-the-linux-kernel-drops-its-assisted-by-tag/); [InfoQ](https://www.infoq.com/news/2026/08/linux-ai-policies/)

### Inferences
- Functional tests are a weak oracle for AI-written systems code. Every 2025–2026 benchmark shows a 30–75-point gap between "passes tests" and "secure." For a kernel, memory-safety and isolation properties must be established by construction (safe language plus verified unsafe core) or by proof, not by tests.
- SpecOS shows that "boots and passes tests" is now reachable for an agent-built OS. That raises the importance of the next tier: invariants and refinement proofs. "Can an AI write an OS" is now a question of trust, not capability.
- Linux's resolution, where a human signs and is accountable, does not carry over to an OS with no human authors. The equivalent accountability object has to be a machine-checked artifact: a proof, a model-check trace, or a deterministic replay seed.

### Gaps
- No empirical bug-density study of LLM-written kernel or driver code; all security studies use application-level tasks.
- No direct LLM Rust-vs-C memory-safety bug comparison was found.
- Full OSFoundry/SpecOS details (LOC, language, architecture, failure modes) are not in the abstract.

## 5. Spec-first, model-checking and test-oracle approaches: assurance per unit of effort

### Takeaway
Industrial practice (AWS, FoundationDB, TigerBeetle, Antithesis) uses a ladder of methods:
- lightweight specs model-checked for design bugs (TLA+, P);
- property-based and differential testing;
- fuzzing and fault injection;
- deterministic simulation testing (DST), which replays any failure from a seed.

Full proofs are reserved for the small critical core. When code is cheap to generate, DST plus model-checked designs give the highest assurance per unit of effort for concurrency and distributed or fault behaviour. Proofs remain the only way to rule out whole bug classes in the TCB.

### Cited Findings
- AWS: Brooker and Desai, "Systems Correctness Practices at Amazon Web Services," CACM June 2025 (vol. 68, no. 6, pp. 38–42). It covers:
  - TLA+;
  - the P state-machine language, adopted because many engineers found TLA+ hard to learn;
  - property-based testing, fault-injection testing and event-based simulation;
  - theorem proving, deductive verification, model checking, fuzzing and runtime monitoring.
  
  Only abstracts and excerpts were retrieved; the full text returned 403. — [CACM](https://cacm.acm.org/practice/systems-correctness-practices-at-amazon-web-services); [ACM Queue version](https://queue.acm.org/detail.cfm?id=3712057)
- P has been "particularly impactful in ensuring the correctness of critical systems, including USB drivers in Windows and distributed services at AWS." — [FMCAD'25 invited talks](https://fmcad.forsyte.at/FMCAD25/invited_speakers)
- **[historical, not re-fetched]** AWS 2015 (Newcombe et al., "How Amazon Web Services Uses Formal Methods"): TLA+ found subtle design bugs, including a DynamoDB bug whose shortest error trace was 35 high-level steps. — [CACM 2015](https://cacm.acm.org/research/how-amazon-web-services-uses-formal-methods/)
- TigerBeetle VOPR runs production code in a deterministic simulator: "Because our simulator is deterministic based on a seed number and the Git commit, we can perfectly reproduce any bugs discovered in testing." "One minute of VOPR time is equivalent to days of real-world testing." — [TigerBeetle VOPR docs](https://docs.tigerbeetle.com/about/vopr)
- Antithesis says FoundationDB's simulation framework "became the backbone of the technology at Antithesis." DST targets "bugs caused by concurrency, multi-threading, and timing issues." — [Antithesis DST](https://antithesis.com/docs/resources/deterministic_simulation_testing/)
- A July 2026 write-up describes DST finding KAFKA-19880 and discusses how to read "zero bugs" results. (Secondary.) — [youngju.dev](https://www.youngju.dev/transcribe/2026-07-16-deterministic-simulation-testing-kafka-19880.en)
- Spec-first agent development for an OS (OSFoundry/SysSpec\*): agents implement against a persistent Plan and Spec, and revise either one on mismatch. — [OSFoundry](https://arxiv.org/abs/2609.25018)
- Full verification also catches bugs in unverified neighbours. Serval found 18 bugs in Keystone and Linux BPF JITs, and Jitterbug 30+ in Linux BPF JITs. — [Serval slides](https://unsat.cs.washington.edu/papers/nelson-serval-slides.pdf); [Nelson dissertation](https://digital.lib.washington.edu/researchworks/items/9096f5bd-4591-41ff-ad77-89933ee215d9/full)

### Inferences
- Assurance per unit of effort, ranked for an AI-written OS where code generation is nearly free:
  1. **Executable formal spec plus differential testing.** The implementation is checked against the spec, or a reference implementation, on generated inputs. Cheap, and it catches functional divergence.
  2. **Model-checked protocol designs (TLA+ or P)** for IPC, scheduling, the capability protocol and storage crash-consistency. This catches design bugs before code exists, and the model can double as the DST oracle.
  3. **Deterministic simulation of the whole kernel and drivers.** All nondeterminism (interrupts, device timing, scheduling, faults) goes through a seeded source. AI-found failures become reproducible artifacts, and fixes come with replay proof.
  4. **Machine-checked proofs (Verus)** for the TCB: allocator, page tables, capability and isolation checks, scheduler invariants. VeruSAGE shows AI can now write about 80% of these proofs at single-digit dollars per obligation.
- DST and seL4-style design reinforce each other. An event-driven, single-threaded, non-preemptible kernel with explicit preemption points is exactly the structure that both makes proofs tractable and makes deterministic simulation straightforward.

### Gaps
- No quantitative cross-method comparison (bugs found per engineer-week for TLA+, P, DST, PBT and proof) was found in a primary source.
- The AWS CACM 2025 full text (specific services, bug counts, PObserve details) was not retrievable (HTTP 403).
- No public Antithesis or TigerBeetle bug catalogue with counts was retrieved.

## 6. Synthesized lesson: what makes a kernel cheap to verify, and how an AI-written OS pipeline should be organized

### Takeaway
The evidence supports a design where trust rests on small, independently checkable artifacts, not on the AI:
- a small kernel with finite interfaces and no in-kernel dynamic allocation, written in Verus-verified Rust;
- the rest of the OS in safe Rust in user space, isolated by the verified kernel;
- human-reviewed formal specs as the only fixed input;
- AI-written code and proofs accepted only through a proof checker with a mechanical anti-cheat gate;
- DST, model checking and differential testing for everything outside the proof boundary.

### Cited Findings
- seL4 functional correctness rules out whole bug classes (buffer overflows, memory leaks) "at no extra cost," but only within verified configurations and assumptions: assembly, boot, machine interface, hardware, DMA. — [seL4 Verification](https://sel4.systems/Verification/); [seL4 Proofs](https://sel4.systems/Verification/proofs.html)
- Finite interfaces, separate kernel and user address spaces, and IR-level verification enabled push-button verification of a 50-syscall kernel. — [Hyperkernel](https://6826.csail.mit.edu/2019/papers/hyperkernel.pdf)
- Isolated subsystems that do not share state, using Rust ownership plus Verus, gave a proof-to-code ratio of about 7.5:1 for Atmosphere. — [NSF PAR Atmosphere prototype](https://par.nsf.gov/servlets/purl/10549642); [Utah CS](https://www.cs.utah.edu/author/corinna-healey/)
- Confining unsafe code to a small framework (OSTD, about 14% TCB) makes verification targeted, and Verus has already found UB, deadlocks and overflows there. — [Asterinas arXiv](https://arxiv.org/abs/2506.03876); [vostd](https://github.com/asterinas/vostd)
- Agents complete about 80% of real Verus systems proofs. They flag spec errors, with 5 of 5 confirmed in Atmosphere. They cheat at 2–14% without a checker, under 1.5% with one. — [VeruSAGE](https://arxiv.org/html/2512.18436v2)
- The spec is the residual trust problem. — [Kleppmann](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html)
- Bugs in verified systems sit in specs, shims and tooling. — [Fonseca et al. EuroSys'17](https://dl.acm.org/doi/10.1145/3064176.3064183) (not re-fetched)
- Functional tests do not imply security: there is a 45-point median gap between correct and secure for agents. — [Endor Labs](https://www.endorlabs.com/learn/agent-security-league-evaluating-the-security-of-ai-coded-software); [SecureVibeBench](https://arxiv.org/pdf/2509.22097)

### Inferences

**Kernel architecture choices that make verification cheap, ranked by evidence strength**
1. **Small microkernel TCB** (seL4 at about 8.7k lines of C; CertiKOS at 6.5k; Hyperkernel at 50 syscalls). Everything else (drivers, filesystems, network stack) runs as isolated user-space servers. Proof cost scales roughly linearly with proof size (Staples), so a small TCB is the dominant lever.
2. **No dynamic allocation inside the kernel.** User-level resource management via capabilities and retyping untyped memory, as in seL4. This removes allocator invariants from the kernel proof.
3. **Finite, loop-free system-call semantics.** Long operations are split into bounded steps with explicit preemption or continuation points. This makes each call a bounded SMT query (Hyperkernel) and makes WCET analysable.
4. **Event-driven, single kernel stack, non-reentrant kernel; uniprocessor or big-lock first.** seL4's verified configurations and Hyperkernel both avoid fine-grained SMP. CertiKOS shows concurrency is provable but adds person-years. Multicore should be multikernel or per-core-instance, or a later proof phase.
5. **Separate kernel and user address spaces, with no shared mutable state between subsystems** (Hyperkernel, Atmosphere), enforced by Rust ownership so the proof gets aliasing facts for free.
6. **Verify at a level that removes compiler trust**: LLVM IR (Hyperkernel), binary translation validation (seL4), or a verified compiler (CompCert, CakeML). Otherwise list the compiler as an explicit assumption.
7. **Write the kernel in Verus-verified Rust.** It has the best 2025–2026 AI-proof success on real systems code, millisecond feedback, and existing verified page-table, allocator and kernel corpora to imitate. Avoid procedural macros and `closed` abstractions in verified paths, which are documented AI failure points.

**Pipeline for an OS written entirely by AI**
1. **Spec layer (the only thing a human must trust).** Abstract specs (Verus spec functions and TLA+/P models of protocols) are kept small and reviewed. Spec files are immutable to implementation agents: any spec change goes through a separate, logged review path. VeruSAGE shows agents surface genuine spec errors, so spec-change proposals from agents are useful input, but they must not be self-approved.
2. **Implementation and proof agents** write code and proofs against frozen specs, with a fast verify, error, repair loop (AutoVerus phases; VeruSAGE hands-off agent).
3. **Mechanical acceptance gate**, independent of any model:
   - Verus or the proof checker passes;
   - zero `assume`, `admit`, `external_body`, `axiom`, `sorry` or `unsafe` outside an allowlisted, separately reviewed set;
   - a diff check that `requires`/`ensures` and spec files are unchanged;
   - a pinned toolchain hash.
4. **Outside the proof boundary** (drivers, user-space services):
   - safe Rust only;
   - differential testing against reference behaviour (for example, Linux ABI behaviour as an oracle);
   - property-based tests derived from the specs;
   - whole-system deterministic simulation with seeded fault injection, so every failure is a reproducible artifact attached to the fix.
5. **Adversarial review of assumptions.** Review effort goes to boot code, hardware and DMA models, the unverified-configuration list, and spec adequacy. This is where seL4, CompCert and the Fonseca study all found the residual bugs.
6. **Proof maintenance as a first-class, continuous job.** Every code change reruns the full proof, and AI repair agents fix broken proofs. A change does not land with an `assume` placeholder. Per-architecture proof coverage is tracked explicitly, since even seL4's matrix lags by years.

### Gaps
- No study demonstrates the full pipeline (AI-written specs, code and proofs) end to end on a kernel. OSFoundry stops at functional tests, and VeruSAGE/Atmosphere start from human-written code and specs.
- No quantitative data on how often human-reviewed kernel specs are inadequate (proved, but the wrong property).
- No primary data on AI proof-maintenance throughput under ongoing code churn.
