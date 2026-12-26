# Distributed OSes, Single-System-Image Clustering, and Multikernel / Disaggregated OS Designs (state as of October 2026)

Scope note: the facts below come from searches and fetches run on 2026-10-19. Three primary PDFs (LegoOS OSDI'18, "Borg, Omega, and Kubernetes", and Waldo et al. TR-94-29) could not be text-extracted: the fetch returned compressed binary or HTTP 403, and no PDF tooling is installed locally. For those papers the notes rely on the authors' abstracts and on secondary summaries, which are labelled as such. Anything marked HISTORICAL describes a system that is no longer developed.

## 1. Classic distributed OSes (Amoeba, Sprite, V, LOCUS, Plan 9, Inferno): which ideas survived, and why the systems lost

### Takeaway
The systems themselves lost. Their narrow, well-specified mechanisms survived and now sit inside mainstream stacks: 9P file sharing (WSL, QEMU/virtio-9p, formerly gVisor) and per-process namespaces (Linux namespaces, the basis of containers). Sprite's transparent process migration worked, but it cost far more to build than expected and kept breaking because it was rarely used. That pattern repeats across the SSI projects in section 2.

### Cited Findings
- HISTORICAL. Sprite process migration met its goal of sharing idle cycles without hurting interactive response time, "however, this capability came at a much greater implementation cost than anticipated. The greatest problem was changes to the rest of the kernel breaking migration when it wasn't used regularly enough to catch problems" (Douglis & Ousterhout status report) — [Sprite archive, proc-mig-status](https://discmaster.textfiles.com/file/16861/Sprite%201984%20-%201993.iso/papers/proc-mig-status.ps/proc-mig-status.pdf)
- HISTORICAL. Sprite's transparency mechanism: each process has a distinguished **home node** that provides kernel services for its whole lifetime, and location-dependent system calls are forwarded to that home node. This is a deliberate residual dependency — [Berkeley TR 1987, Process Migration in the Sprite OS](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1987/5363.html)
- HISTORICAL. "Transparency is ensured by managing shared data structures on a single site and redirecting operations on those structures to the host managing them" — [Douglis & Ousterhout 1991, SP&E](https://web.stanford.edu/~ouster/cgi-bin/papers/migration-spe.pdf)
- HISTORICAL. Measured cost: a remote exec took up to a few hundred milliseconds on a SPARCstation 1 or DECstation 3100. Evicting a migrated process when the workstation owner returned typically took a few seconds. The most common use was pmake (parallel make), and Sprite's was reportedly the only migration facility in practical daily use, for about 2 years — [Douglis 1991 SP&E](https://web.stanford.edu/~ouster/cgi-bin/papers/migration-spe.pdf); [Berkeley TR 1990](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1990/6382.html)
- 9P survives in production. WSL added a 9P file server to the init process of each distro to serve Linux files to Windows. Community analyses describe 9P as WSL2's bottleneck for cross-OS file access — [Wikipedia: 9P (protocol)](https://en.wikipedia.org/wiki/9P_(protocol)); [Microsoft DevBlogs (WSL)](https://devblogs.microsoft.com/commandline/wp-json/wp/v2/posts/4788)
- gVisor originally used a modified 9P2000.L between the sandbox (Sentry) and its file proxy (Gofer). Google found it "chatty" and memory-hungry and replaced it with **LISAFS**, which adds multi-component path-walk RPCs so a path resolves in one round trip instead of one per path component. VFS2 and LISAFS are enabled across GKE and Google's serverless products — [Google Cloud blog: gVisor file system improvements](https://cloud.google.com/blog/products/containers-kubernetes/gvisor-file-system-improvements-for-gke-and-serverless)

### Inferences
- The Sprite status report is the most important single data point for OSN. Transparent migration that is not on the hot path of everyday use rots. Any cluster-transparency mechanism in OSN has to be exercised continuously, for example by making local execution a degenerate case of the same code path, or by running migration on every boot and test.
- The gVisor move from 9P to LISAFS shows that a file protocol that walks one name per message is too chatty once the remote end is more than a few microseconds away. A cluster-native namespace protocol needs batched or compound operations (multi-component walk, open plus read in one message) from day one.
- Sprite's "home node" forwarding is the same pattern MOSIX later called the "deputy". It makes migration transparent by pinning location-dependent state to the origin node, which means the origin node is still a point of failure for a process that has migrated away. This is the core tension between transparency and fault tolerance.

### Gaps
- No primary source was retrieved for Amoeba (Tanenbaum et al.: capabilities, processor pool, FLIP, Bullet file server), the V kernel (Cheriton), LOCUS (Popek: network-transparent file system and process migration, commercialised as part of IBM AIX/TCF), Plan 9 (Pike et al., "Plan 9 from Bell Labs", at 9p.io/sys/doc/9.html) or Inferno/Styx. Their design facts are well known from prior knowledge but were not re-verified this session, and none of their measured results were captured.
- No primary source was captured for the Plan 9 lineage of Linux mount and other namespaces, or for QEMU virtio-9p (VirtFS). The Linux kernel's documentation and LWN's "Namespaces in operation" series credit Plan 9, but this was not fetched.
- No authoritative post-mortem was found explaining why Amoeba and Plan 9 failed commercially. Commonly cited reasons (no binary compatibility with Unix, licensing, the network effects of Unix/Windows) remain uncited here.

## 2. SSI clusters (MOSIX/openMosix, Kerrighed, OpenSSI, VMScluster, Tandem NonStop/Guardian, IBM Sysplex): why the Linux SSI projects died and what made VMS clusters and NonStop succeed

### Takeaway
The Linux SSI projects were out-of-tree kernel patches that could not keep up with Linux 2.6. Cheap multicore removed their main selling point, and most workloads turned out to be I/O-bound rather than CPU-bound. VMScluster and NonStop succeeded commercially because they did not attempt full transparency. Each gave applications explicit, reliable primitives: VMS gave a distributed lock manager with cluster-wide recovery semantics, and NonStop gave process pairs plus transactions. Both were owned end-to-end by one vendor across hardware, OS and storage.

### Cited Findings
- HISTORICAL. openMosix announced its shutdown in 2007, effective March 2008. Its stated reason was that cheap multi-core processors made SSI clustering less important. LWN discussion also blamed its failure to keep up with Linux 2.6. MOSIX itself continued as a separate, non-open project — [LWN 2007](https://lwn.net/Articles/241832)
- HISTORICAL. Commenters argued that modern workloads are more often I/O-bound than CPU-bound, which undercut process-migration SSI — [LWN comments](https://lwn.net/headlines/241832)
- HISTORICAL. Kerrighed was "the more ambitious" option. It had distributed shared memory and supported threaded applications, which openMosix did not. Its last release targeted Linux 2.6.30 (June 2010) — [LWN 2007](https://lwn.net/Articles/241832); [SSI comparison table](https://wikimili.com/en/Single_system_image)
- HISTORICAL. OpenSSI's last listed activity is February 2010, and it only supported Linux 2.6.10 — [SSI comparison table](https://wikimili.com/en/Single_system_image)
- A comparative study of openMosix, OpenSSI and Kerrighed exists (CCGRID 2005) — [HAL: OpenMosix, OpenSSI and Kerrighed: a comparative study](https://hal.archives-ouvertes.fr/hal-01271223)
- VMScluster (still shipping from VMS Software Inc.): OpenVMS supports **96 nodes** in one cluster. Mixed-architecture clusters of up to 150 nodes have been demonstrated but are not supported. Cluster uptimes "are frequently measured in years", and the longest reported is at least **16 years** — [Wikipedia: VMScluster](https://en.wikipedia.org/wiki/VMScluster)
- An HP 2003 presentation gives the VMScluster design limit as 256 nodes and the largest real-world cluster as 151 nodes. This is a secondary slide deck — [HPI mirror, VMS cluster theory](https://osm.hpi.de/serveros/2008/OpenVMS/05_f2003_vms_cluster_theory.pdf)
- The VMS distributed lock manager synchronises cluster-wide access to resources. If a cluster member fails, the DLM releases every lock that member held, "allowing processing to continue on the remaining computers". It is "fully automated and usually requires no explicit system management" — [HPE OpenVMS Cluster Systems docs](https://h41379.www4.hpe.com/doc/731final/4477/4477pro_003.html)
- HISTORICAL but foundational: Jim Gray, "Why Do Computers Stop and What Can Be Done About It?" (Tandem TR 85.7, 1985). Outage causes in Tandem field data were administration **42%**, software **25%**, hardware **18%** and environment **14%**. These figures come from secondary summaries, and the abstract confirms administration and software dominate — [Berkeley summary](https://people.eecs.berkeley.edu/~fox/summaries/dependable/gray_stop.html); [original report copy](https://pages.cs.wisc.edu/%7Eremzi/Classes/739/Fall2018/Papers/gray85-easy.pdf)
- Gray conjectured that most production software faults are **Heisenbugs** (transient), so availability can be raised with restart plus retry. In his data, over 99% of observed bugs were transient. He argued that transactions combined with persistent process pairs give fault-tolerant execution — [Berkeley summary](https://people.eecs.berkeley.edu/~fox/summaries/dependable/gray_stop.html); [All Things Distributed](https://www.allthingsdistributed.com/2017/03/why-do-computers-fail.html)

### Inferences
- **Linux SSI died for three reasons:** (a) the economics of out-of-tree kernel patches — rebasing deep changes to VM, scheduler and VFS onto every upstream release is unsustainable for a small team; (b) the problem it solved, idle-CPU harvesting, was made cheap by multicore; (c) applications had already moved to explicit distribution (MPI, then RPC and services). A from-scratch OS avoids (a) by owning the kernel. It still has to answer (b) and (c) with a workload that actually needs a single image.
- **VMS and NonStop succeeded** because the cluster was transparent for *naming and storage* (cluster-wide file system, shared disks, a common lock namespace) but *explicit for failure* (lock release on node death, process-pair takeover, transaction abort). This is the same line Waldo et al. draw (section 3).
- Gray's finding that administration plus software cause about two-thirds of outages implies that a cluster OS's biggest availability lever is making operations safe (configuration, upgrades, restarts), not hardware redundancy. This matches the Borg/Kubernetes emphasis on declarative desired state (section 5).
- Heisenbug dominance supports building restart-and-retry (supervised processes, idempotent operations, transactional state) into the OS's core service model.

### Gaps
- IBM Parallel Sysplex: no source was retrieved this session. From prior knowledge, it clusters up to 32 z/OS images through a Coupling Facility that provides shared lock, cache and list structures. These facts are unverified here.
- Tandem Guardian internals (message-based kernel, process pairs, checkpointing, ServerNet) and NonStop's current status under HPE: no primary source retrieved.
- No source explains why Kerrighed and OpenSSI ended. Only their last-release dates were found.
- No quantitative MOSIX migration overhead figures were retrieved.

## 3. Waldo et al. "A Note on Distributed Computing" (1994), partial failure, and the fallacies: implications for a transparent cluster OS

### Takeaway
Waldo et al. argue that latency, memory access, partial failure and concurrency make remote objects fundamentally different from local ones. Latency and memory access could in principle be papered over, but partial failure and concurrency cannot. An OS that makes clustering transparent should therefore be transparent for naming, placement and resource access, and must expose failure and indeterminacy explicitly in its interfaces.

### Cited Findings
- "A Note on Distributed Computing", Waldo, Wyant, Wollrath and Kendall, Sun Microsystems Laboratories, 1994 (TR-94-29). It argues that objects interacting in a distributed system must be dealt with differently from objects in a single address space. The differences are **latency, memory access, concurrency and partial failure**. It also argues that systems which hide the distinction "fail to deliver robustness and reliability", and that the small scale of earlier distributed systems masked these failures — [Harvard listing / abstract](https://waldo.scholars.harvard.edu/publications/note-distributed-computing)
- Partial failure, as summarised: in a local system a central authority such as the OS can detect what went wrong. A distributed system has no global state or resource manager, and its components fail independently — [freeCodeCamp summary](https://www.freecodecamp.org/news/a-note-on-distributed-systems-3c796f1eb0a0/)
- Secondary sources disagree on the paper's latency figure: one gives remote calls as 4–5× slower, another as 4–5 *orders of magnitude* slower. Neither was verified against the original, so neither should be cited as Waldo's number — [freeCodeCamp](https://www.freecodecamp.org/news/a-note-on-distributed-systems-3c796f1eb0a0/); [SlideShare](https://www.slideshare.net/slideshow/distributed-computation/38996371)
- The Jini specification, from Waldo's group, adopts the paper's position: masking latency and memory-access differences may be possible, but masking partial failure and concurrency "does not seem logically possible" — [Jini Specifications, A.5 Partial Failure and Concurrency](https://www.oreilly.com/library/view/jinitm-specifications-the/0201726173/0201726173_app01lev1sec5.html)

### Inferences
- The VMS DLM (section 2) shows what "explicit failure" looks like at OS level. Locks held by a dead node are released, and survivors are told so through lock status, so recovery code runs. The OS hides *where* a resource is, but not *that* its owner died.
- Modern interconnects make Waldo's "memory access" difference worse, not better. CXL and RDMA bring remote memory to load/store or one-sided-verb distance, so a stray pointer into a failed host's memory now produces a partial failure in the middle of an instruction (section 7). A cluster-native OS needs a defined fault model for remote memory, such as poison or exceptions on access to a failed region, and lease-based ownership.
- Plan 9 is the instructive counter-example. It made the network transparent *at the file interface*, where every operation can already return an error, so partial failure maps onto existing error paths. Transparency at the system-call layer, where errors are expected, is far more viable than at the memory or procedure-call layer, where they are not.

### Gaps
- The full TR-94-29 text (including the NFS soft-mount/hard-mount example and the "indeterminacy" discussion) could not be fetched (HTTP 403). Those points are from prior knowledge and are not quoted.
- No primary source was retrieved for Deutsch/Gosling's "Fallacies of Distributed Computing" list.

## 4. Multikernel and modern research: Barrelfish, Popcorn Linux, LegoOS, FractOS, Hydra, Twizzler, and 2023–2026 CXL and rack-scale OS work

### Takeaway
Research has repeatedly shown that you can build an OS as a distributed system: per-core or per-device kernels that communicate by messages and replicate state, with performance comparable to Linux on the targeted workloads. The measured costs are real, though. LegoOS was 1.34–1.68× slower than Linux with 25% of the working set local, and its global managers ran on one machine. Popcorn needs a co-designed compiler for migration across instruction sets. CXL-era work (2023–2026) has mostly produced memory pooling, shared-memory databases and device pooling rather than a full rack-scale OS. Isolation and partial failure on shared CXL memory are still open research problems.

### Cited Findings
- **Barrelfish / the Multikernel (Baumann et al., SOSP 2009).** It treats the machine "as a network of independent cores" with no inter-core sharing at the lowest level, and OS functions communicate by message passing. Its three principles are explicit communication, hardware-neutral structure and state replication. Even on cache-coherent hardware, batching and pipelining messages lets a single core reach greater throughput and use less interconnect bandwidth than sequential updates to shared structures. Result: "the performance of a multikernel is comparable with a conventional OS, and can scale better to support future hardware" — [SOSP'09 paper (MIT mirror)](https://pdos.csail.mit.edu/6.828/2010/readings/barrelfish_sosp09.pdf)
- Barrelfish TLB shootdown by message passing is slower than shared-memory IPI methods at small core counts but scales better as cores increase. This is a secondary summary — [UW-Madison CS736 blog](https://pages.cs.wisc.edu/~swift/classes/cs736-sp15/blog/2015/02/the_multikernel_a_new_os_archi.html). Global state is replicated: reads use the local copy, and updates are pushed asynchronously to remote copies — [Columbia lecture](https://www.cs.columbia.edu/~junfeng/11sp-w4118/lectures/l28-multikernel.pdf). The same class blog criticises the paper for not explaining clearly how replica consistency is maintained — [UW-Madison CS736 blog](https://pages.cs.wisc.edu/~swift/classes/cs736-sp15/blog/2015/02/the_multikernel_a_new_os_archi.html)
- **Popcorn Linux (Virginia Tech).** A replicated-kernel OS derived from Linux that provides thread migration and distributed shared memory across machines and across ISAs (x86 and ARM). Migration across ISAs needs a compiler and runtime co-designed with the OS. The 2013 evaluation found the replicated-kernel design did not hurt compute-bound or network workloads relative to standard Linux — [Lyerly dissertation, VT](https://vtechworks.lib.vt.edu/handle/10919/100599); [Popcorn SYSTOR 2013](https://popcornlinux.org/publications/Systor2013_Popcorn_Final.pdf); [Popcorn publications](https://popcornlinux.org/thrusts/heterogeneous-isa-compilation/index.html)
- **LegoOS (Shan et al., OSDI 2018, Best Paper)** — [USENIX](https://www.usenix.org/conference/osdi18/presentation/shan); [Swanson lab news](https://swanson.ucsd.edu/2018/10/08/former-nvsl-postdoc-wins-best-paper-award-at-osdi18/). Figures below are from [The Morning Paper summary](https://blog.acolyer.org/2018/10/22/legoos-a-disseminated-distributed-os-for-hardware-resource-disaggregation/):
  - The "splitkernel" splits the OS into loosely coupled monitors, one per hardware component (process, memory, storage), which communicate only through network messages. There are only two global tasks: resource allocation and failure handling.
  - There is **no writable shared memory across processors**. Processor components (pComponents) hold only a virtually addressed cache (ExCache). Memory components (mComponents) own page tables and TLBs.
  - The unmodified Linux syscall ABI is supported.
  - The three global resource managers (GPM, GMM, GSM) **run on one Linux machine**.
  - Code size: 206K SLOC, of which 56K are drivers.
  - Evaluation used hardware *emulated* on commodity servers over RDMA/InfiniBand.
  - With about 25% of the working set in local memory, LegoOS was **1.68× slower** than Linux for TensorFlow (256 MB ExCache) and **1.34× slower** for Phoenix (512 MB ExCache). It was still better than swapping to remote memory, NVMe or ramdisk.
  - MTTF improved **17–49%** over an equivalent monolithic cluster, assuming independent failures.
  - The design depends on strong temporal locality.
  - The authors' abstract: "performance is comparable to monolithic Linux servers, while largely improving resource packing and failure rate" — [USENIX](https://www.usenix.org/conference/osdi18/presentation/shan)
- **FractOS (EuroSys 2022)**, "Slashing the Disaggregation Tax in Heterogeneous Data Centers with FractOS". A distributed OS in which devices (GPUs, NVMe, FPGAs, SmartNICs) are first-class participants. They do peer-to-peer data transfers and task invocations without central CPU or OS control, use capability-based secure interaction, and an isolated OS layer runs on host CPUs and SmartNICs. Real heterogeneous applications ran **47% faster** with **3× less network traffic** — [Imperial LSDS](https://lsds.doc.ic.ac.uk/content/slashing-disaggregation-tax-heterogeneous-data-centers-fractos); [paper PDF](https://www.doc.ic.ac.uk/~lvilanov/publications/files/eurosys22_fractos.pdf)
- **CXL-era systems, 2023–2026:**
  - Pond (ASPLOS 2023, Microsoft Azure): CXL memory pooling across 16 sockets reduces DRAM cost by **7%**, with performance within **1–5%** of same-NUMA allocation. The poster gives 7–9% across 158 workloads. Pools of 8–16 sockets capture most of the benefit. Azure measured up to **30% of DRAM stranded**. CXL access added roughly 70–90 ns, about 2× local latency, with measured slowdown configurations of 142 ns and 255 ns, and switches add more — [Pond arXiv](https://arxiv.org/pdf/2203.00241); [ASPLOS'23 poster](https://people.cs.vt.edu/huaicheng/p/asplos23-pond-poster.pdf); [slides](https://people.cs.vt.edu/huaicheng/s/asplos23-pond-slides-a.pdf)
  - "Partial Failure Resilient Memory Management System for (CXL-based) Distributed Shared Memory" (SOSP 2023), found cited in other CXL papers, establishes partial failure of shared CXL memory as an OS-level problem — [cited in Space-Control arXiv](https://arxiv.org/html/2603.06951)
  - **Tigon** (OSDI 2025): a distributed database for a CXL pod — [cited in Space-Control](https://arxiv.org/pdf/2603.06951). **Pasha** (CIDR 2025): a database architecture for CXL pods — [CIDR 2025](https://vldb.org/cidrdb/papers/2025/p8-huang.pdf)
  - **Oasis** (SOSP 2025): pools PCIe devices (NICs, SSDs) within a rack over CXL. I/O buffers and signalling channels live in shared CXL memory, and the authors note that cache coherence is needed to avoid explicit cache-maintenance instructions — [Oasis SOSP'25](https://drkp.net/papers/oasis-sosp25.pdf)
  - **Space-Control** (arXiv, March 2026): "existing CXL sharing mechanisms enforce coarse-grained, host-level permissions only", which leaves process-level isolation of shared CXL memory to the OS. It proposes mechanisms for that isolation — [arXiv 2603.06951](https://arxiv.org/html/2603.06951)
  - **Aquifer** (arXiv 2026): hierarchical memory pooling with CXL plus RDMA for microVM snapshots — [arXiv 2606.24079](https://arxiv.org/pdf/2606.24079)

### Inferences
- **Recurring design lesson.** The successful research OSes (Barrelfish, LegoOS, FractOS) all *avoid shared mutable state across failure or coherence domains*. They use message passing and replication, and give each piece of state one owner. LegoOS explicitly forbids writable shared memory across processors. This is the strongest guidance for OSN: build the kernel as a set of state-owning services addressed by messages, so "local" and "remote" differ in latency and failure model but not in programming model.
- **Locality is mandatory.** LegoOS's slowdown of up to 1.68× at 25% local memory, and Pond's choice to place most VM memory locally while using CXL as the overflow tier, show that a transparent remote-memory OS still needs a placement and caching policy that keeps the hot working set local.
- **Single points of control persist.** LegoOS's global managers ran on one node. Any OSN cluster control plane needs replicated, consensus-backed global state (section 5) from the start, not as a later addition.
- **Heterogeneity.** Popcorn shows that migration across ISAs is feasible but needs compiler co-design: common stack and frame layout, plus transformation points. If OSN wants mixed x86/ARM/RISC-V clusters with migration, the toolchain is part of the OS.
- **CXL-era OSes are not built yet.** As of 2026 the published work treats CXL shared memory as a substrate for databases (Tigon, Pasha), device pooling (Oasis) and memory tiers (Pond), not as a general SSI memory. Isolation (Space-Control) and partial failure (SOSP'23) are open problems, which is an opening for a new OS but also a warning.

### Gaps
- Hydra (whether "Hydra: Resilient and Highly Available Remote Memory", FAST 2022, or the CMU Hydra multiprocessor OS of the 1970s was meant): no sources retrieved.
- Twizzler (USENIX ATC 2020; global object space with 128-bit object IDs, intended to extend across machines): no sources retrieved this session.
- Popcorn ASPLOS 2017 ("Breaking the Boundaries in Heterogeneous-ISA Datacenters") quantitative energy and performance numbers: not retrieved.
- Barrelfish exact TLB-shootdown latency figures and the replica-consistency protocol: in the paper, but not extracted.
- The OSDI'25 and SOSP'25 programmes were not checked directly, so a complete list of 2025–2026 CXL OS papers is not established. No search result showed a full general-purpose rack-scale or CXL SSI OS published in 2025–2026.

## 5. Consensus and fault tolerance as OS primitives (Paxos/Raft, CRDTs, deterministic replication)

### Takeaway
No mainstream OS kernel has consensus built in. In practice consensus lives in a small replicated metadata service beside the OS: Chubby and a Paxos-based store for Borg, etcd/Raft for Kubernetes. Fault tolerance at OS level has historically meant process pairs plus transactions (NonStop) or lock recovery (VMS). The closest research to "consensus or transactions as the OS core" is DBOS, which stores all OS state in a transactional database.

### Cited Findings
- DBOS ("DBOS: A proposal for a data-centric operating system", VLDB 2020 workshop/journal; "A Progress Report on DBOS", CIDR 2022; Stonebraker, Zaharia et al.; MIT, Stanford, CMU, Google, VMware) proposes that "all operating system state should be represented uniformly as database tables, and operations on this state should be made via queries from otherwise stateless tasks" — [CIDR 2022](https://vldb.org/cidrdb/2022/a-progress-report-on-dbos-a-database-oriented-operating-system.html); [Stanford MAST](https://mast.stanford.edu/pubs/dbos_a_proposal_for_a_data_centric_operating_system)
- DBOS went commercial as DBOS Inc. Its product, DBOS Cloud, is a *transactional serverless application platform*, not a general-purpose OS. Part of the motivation was Databricks putting scheduling state in Postgres and running scheduling as a SQL application — [InfoWorld](https://www.infoworld.com/article/3714441/dbos-cloud-overturns-database-on-os-conventions-for-speed.html); [runtime.news](https://runtime.news/dbos-could-be-a-serverless-breakthrough)
- Gray (1985): transactions plus persistent process pairs give fault-tolerant execution, and restart plus retry handles the dominant Heisenbug class — [Berkeley summary](https://people.eecs.berkeley.edu/~fox/summaries/dependable/gray_stop.html)
- VMS DLM: automatic release of a failed node's locks is the OS-level recovery primitive — [HPE docs](https://h41379.www4.hpe.com/doc/731final/4477/4477pro_003.html)
- Barrelfish replicates OS state across cores and keeps replicas in agreement by messages instead of shared memory — [SOSP'09](https://pdos.csail.mit.edu/6.828/2010/readings/barrelfish_sosp09.pdf)

### Inferences
- Combining Barrelfish (replicated state kept in agreement by messages), DBOS (OS state as transactional tables) and Borg/Kubernetes (a small consensus store as the source of truth) suggests an OSN layering. Each node keeps a local kernel with node-local state. Cluster-global state (membership, naming, placement, leases, configuration) lives in a small replicated log using Raft or Multi-Paxos. Per-object ownership with leases avoids consensus on the data path.
- CRDTs fit OS state that tolerates eventual convergence and must stay writable during partitions, such as metrics, membership gossip and some namespace metadata. Locks, allocation and leases need linearizable consensus. Which state gets which treatment is a design decision OSN has to make explicitly.

### Gaps
- No source was retrieved this session for Raft (Ongaro & Ousterhout, ATC 2014), Paxos, Chubby, Delos (Meta, OSDI 2020, "Virtual Consensus"), or etcd as the Kubernetes store. These are well known but unverified here.
- No source was found for any production OS that runs consensus *inside the kernel*. Research on deterministic replication at OS level (e.g., replicated VMs or deterministic multithreading) was not searched.
- No source was found for CRDTs used as OS primitives.

## 6. Today's de facto cluster OS: Kubernetes, Borg/Omega, Nomad, Mesos (retired)

### Takeaway
Kubernetes has become the "cluster OS" in practice. It does scheduling, naming and service discovery, desired-state reconciliation, health checking and restart, rolling upgrade, configuration and secrets distribution, and network identity for each pod. It runs as user-space control loops over unmodified per-node Linux kernels. The Borg-to-Kubernetes lessons (labels instead of encoded names, an IP per pod instead of shared host ports) are exactly the naming and identity problems a cluster-native OS would own. In 2025–2026 surveys, practitioners' biggest complaints are cultural and organisational, followed by security, complexity and networking. Mesos was formally retired in 2025.

### Cited Findings
- Borg had no labels. Users packed metadata into Job names up to **180 characters** and parsed them with regular expressions. Kubernetes made labels and label selectors a core concept, and Services map a name to a dynamic set of pods chosen by a selector — [ITNEXT: Kubernetes, The Road to 1.0](https://itnext.io/kubernetes-the-road-to-1-0-525a9420fdf0); [Kubernetes blog: Borg, the predecessor to Kubernetes (2015)](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)
- In Borg, tasks on a machine shared the host IP and port space. Kubernetes gave each pod its own IP so pods "can be treated much like VMs or physical hosts" with the full port space, which makes off-the-shelf software easy to run. A routable, dynamically allocated IP per pod was controversial at the time — [Kubernetes blog 2015](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/); [ITNEXT](https://itnext.io/kubernetes-the-road-to-1-0-525a9420fdf0)
- **Mesos retired.** The Apache Attic lists Mesos as retired in **August 2025**, with the move to the Attic completed in **October 2025**. A 2021 attempt to retire it was reversed. Apache Aurora, a Mesos framework, was retired in February 2020. A community fork named "Clusterd" exists — [Apache Attic: Mesos](https://attic.apache.org/projects/mesos.html); [Wikipedia: Apache Mesos](https://en.wikipedia.org/wiki/Apache_Mesos); [Apache Attic: Aurora](https://attic.apache.org/projects/aurora.html)
- CNCF 2024 annual survey (published 2025): the top challenge is now cultural change (**55%**). Security fell from 42% to **37%** (4th) and complexity from 38% to **35%** (6th) — [SD Times](https://sdtimes.com/softwaredev/report-security-is-no-longer-the-top-challenge-in-cloud-native-environments/)
- CNCF 2024 Ecosystem Gaps survey (about 300 developers): traditional security approaches are insufficient for multi-cluster and multi-cloud topologies — [CNCF Ecosystem Gaps 2024](https://cncf.io/wp-content/uploads/2024/11/CNCF_2024_Ecosystem-Gaps-Survey-Report_v2.pdf)
- CNCF on its 2025 survey: challenges are "cultural, not technical", and complexity persists. No percentages were given in the source found — [CNCF news, Feb 2026](https://www.cncf.io/news/2026/02/26/tfir-why-cloud-native-success-depends-on-culture-not-technology-and-open-models-save-25b/)
- Trade press reported in 2025–2026 that Kubernetes networking complexity is rising, with teams struggling with observability, egress control, multi-cluster security and tool sprawl. This is secondary, with no figures — [Cloud Native Now: Kubernetes networking](https://cloudnativenow.com/tag/kubernetes-networking)

### Inferences
- **What a cluster-native OS would absorb from Kubernetes:**
  - cluster-wide naming (labels/selectors becoming a native namespace query)
  - network identity per workload (IP-per-pod becoming per-process or per-capability addressing)
  - desired-state reconciliation of process groups (Deployments becoming supervised, replicated process sets)
  - restart and health checking (Gray's restart-and-retry)
  - scheduling and placement
  - config and secret distribution (a replicated store)
  - rolling upgrade
  
  The fact that Kubernetes needs a CNI plugin, a service mesh, kube-proxy/iptables or eBPF, CoreDNS and etcd shows how much it re-implements above an OS that is unaware of the cluster.
- The persistent "complexity" and "networking" complaints come largely from layering: per-node kernel networking, then overlay or CNI, then Services, then mesh. An OS with cluster-scoped naming and transport built in could collapse these layers. That is the strongest practical argument for OSN's premise.
- Kubernetes deliberately does *not* hide distribution. Pods die, IPs change, clients retry. That makes it Waldo-compliant, and it is a reason Kubernetes succeeded where SSI failed.

### Gaps
- The primary paper "Borg, Omega, and Kubernetes" (Burns, Grant, Oppenheimer, Brewer, Wilkes; ACM Queue 14(1), 2016) could not be read: ACM Queue returned 403 and the Google PDF was binary. Its specific "things to avoid" list (e.g., job-number-based naming, IP-per-machine, exposing raw state) and its open problems (configuration, dependency management) are from prior knowledge and are unverified here.
- No primary 2025 CNCF survey percentages were found.
- HashiCorp Nomad's current status (BSL licence change 2023, IBM acquisition 2025) and its design trade-offs (single binary, simpler than Kubernetes) were not searched.
- The volume and character of "YAML fatigue" complaints were not quantified.

## 7. Interconnects: RDMA/RoCE, CXL 3.x, Ultra Ethernet, NVLink-scale fabrics — new primitives and their consistency/failure caveats

### Takeaway
As of 2026 the interconnects offer three new OS primitives: (1) cache-coherent load/store to memory shared by many hosts (CXL 3.x global fabric-attached memory with back-invalidate snooping), (2) one-sided remote reads and writes (RDMA/RoCE and the Ultra Ethernet Transport), and (3) rack-scale accelerator memory domains (NVLink NVL72). The caveats: CXL multi-host sharing at scale exists in the spec but not in deployed systems, adds about 2× local DRAM latency and more with switches, enforces only host-level permissions, and has no answer for partial failure. Ultra Ethernet 1.0 is new (June 2025) and its scale claims are vendor statements.

### Cited Findings
- **CXL 3.0/3.x fabric:**
  - Port Based Routing supports up to **4096 nodes**. A Global Fabric Attached Memory (GFAM) device can be shared by up to 4095 hosts, while a logical-device FAM supports up to **16 hosts**. These are specification ceilings, with no independent evidence of deployed 4096-node fabrics — [CXL 3.0 white paper](https://computeexpresslink.org/wp-content/uploads/2023/12/CXL_3.0_white-paper_FINAL.pdf); [CXL 3.0 webinar Q&A](https://computeexpresslink.org/blog/cxl-3-0-webinar-qa-recap-1075/)
  - CXL 3.0 adds **back-invalidate (BI)**, which lets a device invalidate host CPU caches to keep multi-host shared memory coherent. The BI function must be in the GFAM device itself, not the switch — [CXL 3.0 webinar Q&A](https://computeexpresslink.org/blog/cxl-3-0-webinar-qa-recap-1075/); [OFA 2023 workshop](https://www.openfabrics.org/wp-content/uploads/2023-workshop/2023-workshop-presentations/day-2/202_MWagh.pdf)
  - Rack-scope disaggregated memory latency is projected at under 600 ns — [Hot Chips 2022 CXL3 tutorial](https://hc34.hotchips.org/assets/program/tutorials/CXL/Hot%20Chips%202022%20CXL3%20Fabric%20Intro%20and%20use%20cases.pdf)
  - Measured CXL expander latency is about 70–90 ns added, roughly 2× local DRAM, and switches add more. The Intel port round trip is about 25 ns — [Pond slides](https://people.cs.vt.edu/huaicheng/s/asplos23-pond-slides-a.pdf); [Pond arXiv](https://arxiv.org/pdf/2203.00241)
  - Host-level permissions only: "existing CXL sharing mechanisms enforce coarse-grained, host-level permissions only" — [Space-Control, arXiv 2026](https://arxiv.org/html/2603.06951)
  - The CXL Consortium itself promotes memory sharing for emerging applications (webinar, June 2025) — [CXL Q2-2025 webinar](https://computeexpresslink.org/wp-content/uploads/2025/06/CXL_Q2-2025-Webinar_FINAL.pdf)
- **Ultra Ethernet 1.0:**
  - Published **11 June 2025** after slipping from a planned Q3-2024 release. It is about 562 pages and publicly available.
  - It is a full-stack spec covering NICs, switches, optics and cables, with the **Ultra Ethernet Transport (UET)**: modern RDMA over Ethernet/IP, plus congestion control, in-network collectives, security and link-layer changes. It defines profiles including "AI Base" and "HPC" (MPI semantics).
  - It claims scalability "to millions of endpoints"; that claim is vendor-stated — [Phoronix](https://phoronix.com/news/Ultra-Ethernet-1.0-UEC); [HPCwire, Sep 2025](https://www.hpcwire.com/2025/09/09/ultra-ethernet-has-arrived-one-network-to-rule-them-all/); [ADMIN Magazine](https://www.admin-magazine.com/News/Ultra-Ethernet-Consortium-Releases-1.0-Specification); [Glenn Lockwood notes](https://glennklockwood.com/garden/Ultra-Ethernet)
- **NVLink:**
  - The Blackwell GB200 NVL72 joins 72 GPUs in one NVLink domain with **130 TB/s** aggregate GPU bandwidth (all-to-all), 1.8 TB/s per GPU.
  - Vera Rubin NVL72 is quoted at **260 TB/s**, 3.6 TB/s per GPU, as 72 fully connected GPUs in a non-blocking fabric.
  - **NVLink Fusion** lets third-party CPUs and XPUs join the NVLink scale-up fabric.
  - Metrics differ (aggregate vs per-direction, all-to-all vs all-reduce), so compare carefully — [NVIDIA NVLink page](https://www.nvidia.com/en-us/data-center/nvlink/); [HOTI 2025 NVLink Fusion talk](https://hoti.org/assets/slides/2025_08_21_day2_Invited_talk_NVIDIA_NVLink_Fusion.pdf)
- **RDMA in disaggregated OSes:** LegoOS used a custom RDMA-based RPC framework. It removed physical-to-virtual translation to save NIC SRAM, and also shipped socket-over-RDMA and TCP stacks. It projected 200 Gbps InfiniBand to be only 2–4× slower than the memory bus — [Morning Paper on LegoOS](https://blog.acolyer.org/2018/10/22/legoos-a-disseminated-distributed-os-for-hardware-resource-disaggregation/)
- Oasis (SOSP'25) needed cache-coherent CXL shared memory for I/O buffers and signalling between hosts. Without coherence, explicit cache-maintenance instructions are required — [Oasis](https://drkp.net/papers/oasis-sosp25.pdf)

### Inferences
- **The new primitives for an OS:**
  - (a) cross-host shared memory, which could carry cluster-wide page caches, zero-copy IPC between hosts, shared lock tables (a hardware-assisted VMS DLM) and replicated-log buffers
  - (b) one-sided RDMA reads and writes, which allow remote memory access without the remote CPU, remote paging (LegoOS-style), and fast consensus log replication
  - (c) in-network collectives (UET), which could offload barriers and reductions
- **The caveats that must shape the OSN design:**
  - (1) A host failing while holding cache lines or locks in shared CXL memory is a partial failure in the middle of a memory access. The OS needs leases, fencing, and recovery of shared-memory structures (SOSP'23 work).
  - (2) Permissions are per host, so the OS must enforce per-process isolation itself (Space-Control).
  - (3) Coherence is limited by snoop-filter and back-invalidate capacity and distance. Expect software-managed or non-coherent sharing beyond a pod of roughly 8–16 hosts, matching Pond's finding that 8–16 sockets capture most of the benefit.
  - (4) Latency is NUMA-like at best (about 2× DRAM) and microsecond-scale over RDMA. That keeps Waldo's latency and memory-access distinctions alive, just smaller.
- **Tiering for OSN:** a pragmatic design would treat a CXL pod (8–16 hosts) as one coherent "near" domain where shared-memory primitives are used, and the wider cluster (Ethernet/UET/RDMA) as a message-passing domain. That is the Barrelfish model applied hierarchically.

### Gaps
- No primary measurements were retrieved for RoCE/RDMA failure semantics (e.g., queue-pair errors after a remote node dies, PFC deadlock or pause storms) or one-sided-verb atomicity limits.
- No details were found on CXL 3.1/3.2 (2023–2024) additions such as Trusted Security Protocol or fabric management, or on CXL 4.0 if released by late 2025. Not searched.
- No independent evidence was found of shipping multi-host coherent CXL 3.x shared-memory systems in production as of October 2026. All 4096-node figures are spec maximums.
- How UET's semantics (e.g., ordering, reliability modes) compare to InfiniBand verbs was not extracted from the specification.
