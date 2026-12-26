# Hardware Landscape (Oct 2026) and Adoption Barriers for a New OS

Scope note: research done 2026-10-19. Many 2026 hardware figures come from launch coverage that repeats vendor claims; this is flagged where it matters. Facts dated before 2025 are marked **[historical]**.

---

## 1. Many-core CPUs, chiplets/NUMA, and the cost of coherence at scale

### Takeaway
In 2026 a single server socket has 88 to 288 cores: AMD Venice has 256 Zen 6 cores, Intel Clearwater Forest has 288 E-cores, AWS Graviton5 has 192 Arm cores and Nvidia Vera has 88. Almost all of them are built from chiplets, with very large shared L3 and 12 to 16 memory channels. An OS whose shared kernel state assumes a "small SMP" machine is designing for hardware that is a decade old. The multikernel argument (explicit messages and replicated state instead of shared coherent state) is the established research answer.

### Cited Findings
**x86-64**
- AMD EPYC "Venice" (6th gen, Zen 6) launched at Advancing AI 2026 on July 22, 2026. The flagship EPYC 9996 has **256 cores / 512 threads**, 2.55 GHz base and 4.1 GHz boost. The previous "Turin" generation topped out at 192 cores. — [Digital Citizen](https://www.digitalcitizen.life/amd-epyc-venice-launches-with-up-to-256-zen-6-cores-and-strong-agentic-ai-performance-claims/); [HWBusters](https://hwbusters.com/news/amd-launches-zen-6-with-epyc-venice-256-cores-on-tsmc-2nm/)
- Venice uses 2 nm compute dies and a 6 nm I/O die (chiplet design) on a new SP7 socket with **16 DDR5 memory channels (~1.6 TB/s)** and **PCIe 6.0**. AMD claims ">70%" higher performance than Turin; that is a vendor claim. — [VRLA Tech](https://vrlatech.com/amd-epyc-9006-venice-zen-6-server-cpu/); [Digital Citizen](https://www.digitalcitizen.life/amd-epyc-venice-launches-with-up-to-256-zen-6-cores-and-strong-agentic-ai-performance-claims/)
- Intel Xeon 6+ "Clearwater Forest", Intel's first 18A server CPU, launched in 2026. Most coverage dates the launch to Computex; one source says MWC. The flagship Xeon 6990E+ has **288 Darkmont E-cores and no Hyper-Threading**, double Sierra Forest's 144. — [Neowin](https://www.neowin.net/amp/computex-2026-intel-launches-xeon-6-with-up-to-288-e-cores/); [TweakTown](https://www.tweaktown.com/news/111983/intel-officially-launches-xeon-6-plus-clearwater-forest-cpus-up-to-288-cores-built-on-intel-18a/index.html)
- Clearwater Forest packaging: **12 compute chiplets × 24 cores** (18A) on **3 base tiles** (Intel 3, holding the L3 and memory logic), plus **2 I/O chiplets** (Intel 7). It has **576 MB L3**, 12-channel DDR5-8000 and a 450 W TDP (330 W profile optional). Xeon 7 "Diamond Rapids" was previewed for 2027 with PCIe 6.0. — [Club386](https://www.club386.com/intel-xeon-6-clearwater-forest-server-cpus/); [TechSpot](https://www.techspot.com/community/topics/intel-launches-xeon-6-clearwater-forest-with-288-e-cores-on-18a-node-teases-diamond-rapids-for-2027.297679/)

**Arm**
- Nvidia **Vera** (unveiled at GTC 2026) has **88 custom "Olympus" Arm cores**. Grace had **72 off-the-shelf Neoverse V2 cores**. Vera uses "spatial multithreading", which partitions execution units, caches and register files between threads instead of time-slicing them. Each core has 2 MB of L2 and the chip has 164 MB of shared L3 (Grace: 114 MB). Memory is up to 1.5 TB of LPDDR5X SOCAMM at 1.2 TB/s. — [TechSpot](https://www.techspot.com/news/111712-nvidia-unveils-vera-88-core-arm-cpu-ai-analytics-racks.html)
- Nvidia says Vera puts all 88 cores in a **single domain with no NUMA penalty**. Early Phoronix testing reportedly found it 63% faster than Grace and ~10% ahead of a 64-core EPYC 9575F. Nvidia sells a liquid-cooled rack of 256 Vera CPUs. — [TechSpot](https://www.techspot.com/news/111712-nvidia-unveils-vera-88-core-arm-cpu-ai-analytics-racks.html) (thread count was reported inconsistently in search summaries and is omitted here)
- AWS **Graviton5** has **192 cores in a single socket** (Graviton4: 96). It reached GA on **June 10, 2026** in M9g/M9gd instances. AWS reports a 5× larger L3, DDR5-8800, PCIe Gen 6 and up to 33% lower inter-core latency than Graviton4. — [The Register](https://www.theregister.com/2025/12/04/amazon_graviton_5/); [InfoQ](https://infoq.com/news/2026/06/aws-graviton5-ga/)
- Microsoft **Cobalt 200** is reported to have **132 Neoverse V3 cores across two chiplets**. This is a single secondary source and is unconfirmed. — [HWCooling](https://www.hwcooling.net/nejvykonnejsi-arm-procesor-pro-servy-graviton5-ma-192-jader/)

**Coherence / OS structure**
- **[historical, 2009]** *The Multikernel* (Barrelfish, SOSP 2009) treats the machine as "a network of independent cores" with **no inter-core sharing at the lowest level**. OS state is replicated rather than shared and kept consistent by message passing. Its design principles are "make all inter-core communication explicit", "make OS structure hardware-neutral" and "view state as replicated instead of shared". The authors reported performance comparable to a conventional OS, with better scaling prospects. — [Baumann et al., SOSP'09 PDF](https://pdos.csail.mit.edu/6.828/2010/readings/barrelfish_sosp09.pdf); [Microsoft Research blog](https://www.microsoft.com/en-us/research/blog/barrelfish-exploring-multicore-os/)
- A summary of the paper's motivation: as core counts grow, updating shared state through cache coherence becomes slower than sending a message to each core and applying the update locally. — [Barrelfish SOSP'09 (Colorado mirror)](https://home.cs.colorado.edu/~rhan/CSCI_5573_Fall_2011/Papers/sosp09-barrelfish.pdf)

### Inferences
- Topology is now hierarchical on every vendor: cores sit in a CCD or compute chiplet, chiplets sit on a base tile or I/O die, and the I/O die connects to memory channels and the socket. The design questions for a new OS are therefore locality-aware scheduling and allocation, per-chiplet or per-core kernel state, and avoiding global locks and shared cache lines. Bolting NUMA awareness on later is the wrong order.
- The 288-core part has no SMT, and Vera uses partitioned "spatial" SMT. Both suggest that a "thread = core" model with dedicated cores (as in IX and Demikernel, section 3) is practical at this scale.
- Nvidia's single-NUMA-domain claim for Vera contrasts with AMD and Intel's chiplet NUMA. A new OS should still treat topology as data discovered at boot, never as a constant.

### Gaps
- No source found for **AmpereOne / AmpereOne M** core counts or 2026 status.
- No primary source found that quantifies coherence cost (cycles per contended line) on the 2026 parts.
- AMD's SKU-level CCD count and L3 per CCD for Venice were not confirmed.

---

## 2. Heterogeneous compute, and the position papers: Roscoe (2021), Pike (2000), "Datacenter as a Computer"

### Takeaway
Much of the compute in a 2026 server sits outside the CPU OS's control: GPUs, and DPUs that are themselves 64-core Arm computers running their own OS. Roscoe's 2021 keynote argues that OS research still models hardware as "essentially a multiprocessor VAX" and controls only a fraction of the real machine. Pike argued in 2000 that external standards absorb almost all of a new OS's effort.

### Cited Findings
- **Nvidia BlueField-4 DPU** (announced Oct 2025; "expected to launch in early availability as part of NVIDIA Vera Rubin platforms in 2026"). It has **64 Arm Neoverse V2 cores**, **800 Gb/s** of networking via integrated ConnectX-9, a **PCIe Gen 6 x16** host interface and **128 GB LPDDR5**. Transistor counts conflict between sources (126 B vs 64 B). — [Converge Digest](https://convergedigest.com/nvidia-launches-bluefield-4-dpu/); [AIwire](https://dev.aiwire.net/2025/10/29/nvidia-cranks-its-bluefield-4-dpu-to-800-gbps/)
- **Roscoe, "It's Time for Operating Systems to Rediscover Hardware"** (joint ATC/OSDI 2021 keynote, ETH Zürich). The abstract says OS research has fallen behind hardware. Hardware has changed radically, even within the last decade, but most OS work, including non-Linux work, "assumes a simplified hardware model that is essentially a multiprocessor VAX". Architecture and security researchers engage with real hardware while OS researchers are "mostly in denial". OS work was "not even a full session" at OSDI. He proposes re-engaging with real hardware and calls it an opportunity. His group builds **Enzian**, a hybrid CPU/FPGA research machine. — [USENIX abstract](https://www.usenix.org/conference/osdi21/presentation/fri-keynote)
- A secondhand summary of the talk says the "operating system" now controls only a fraction of a modern computer; the rest is firmware and other processors. Outdated mental models leave systems "artificially constrained, insecure", with components that don't account for each other. It also says hardware is increasingly designed to expose a Linux-controllable interface, which entrenches Linux. — [TUHS list, Sept 2021](https://www.tuhs.org/pipermail/tuhs/2021-September/024386.html) (secondary; the full talk was not retrieved)
- **[historical, 2000]** Pike's *Systems Software Research is Irrelevant* calls itself a polemic distilling "the pessimistic side of my feelings about systems research". — [doc.cat-v.org](https://doc.cat-v.org/bell_labs/utah2000/) (page returned HTTP 402 to the fetcher, so the text could not be retrieved)
- **[historical, 2005, secondary]** A FOSDEM 2005 Plan 9 talk states: "approximately 90% of the time spent in Plan 9 was directly or indirectly related to implementation of various standards". This is the commonly cited figure behind Pike's "standards trap" argument. — [Uriel, FOSDEM 2005 slides](https://plan9.io/sources/contrib/uriel/slides/fosdem2005/slides.ms)
- **Barroso, Hölzle & Ranganathan, *The Datacenter as a Computer*, 3rd ed.** (2018/2019, open access) treats the warehouse-scale computer as one machine whose hardware and software are co-designed. The 3rd edition adds public cloud, ML, specialized accelerators, and power, cooling and uptime. — [Springer (open access)](https://link.springer.com/10.1007/978-3-031-01761-2); [OAPEN](https://library.oapen.org/handle/20.500.12657/61844)

### Inferences
- The CPU kernel is now one participant among several OS instances on a single node: the host kernel, DPU Linux, GPU firmware/GSP, BMC and PSP/TDX module. A design that treats the node as a small distributed system, in the multikernel style extended to devices, takes Roscoe's critique seriously. A design that treats accelerators as opaque devices behind userspace drivers (the CUDA model) inherits the status quo.
- Pike's argument suggests the bulk of a new OS's effort will go to standards and compatibility (TCP/IP, TLS, POSIX, file formats, the web), not to the novel core. The project plan should budget for that rather than for the kernel.

### Gaps
- Pike's verbatim text, including the list of standards a viable system "must honor", could not be retrieved: cat-v.org returned 402 and herpolhode.com failed. The 90% figure is from a 2005 secondary slide deck, not from Pike's essay itself.
- Roscoe's two concrete proposals are not in the abstract, and the slides or video were not retrieved.
- No primary source was retrieved on how 2026 OSes manage NPUs or GPUs beyond "device behind a vendor userspace stack".

---

## 3. Confidential computing (SEV-SNP, TDX, Arm CCA) and trust boundaries

### Takeaway
In SEV-SNP and TDX the hypervisor and cloud operator are formally adversaries for confidentiality and integrity, though not for availability. Guest code therefore has to distrust everything the host presents: devices, memory maps, interrupts and firmware data. Device trust (TDX Connect / TDISP) and Arm CCA were still maturing in 2026.

### Cited Findings
- AMD's SEV-SNP threat model treats the cloud provider as untrusted. It may run a malicious hypervisor, guests or host applications, and may misconfigure the platform. The provider is "not trusted with confidentiality or integrity" but **is trusted for availability**. In SNP the AMD security processor produces an attestation report of the launch measurement, and the **guest owner**, not the platform, decides whether to release secrets. — [AMD, Linux Security Summit slides](https://www.amd.com/content/dam/amd/en/documents/developer/lss-snp-attestation.pdf)
- Earlier SEV and SEV-ES lacked memory integrity protection, so components with memory access had to be trusted. SEV-SNP and Intel TDX add integrity, which removes those components from the TCB. — [FAU lecture slides, AMD SEV / Intel TDX](https://sys.cs.fau.de/extern/lehre/ws22/akss/material/amd-sev-intel-tdx.pdf)
- Boot firmware was designed assuming a cooperative hypervisor. A compromised hypervisor "can report fake devices, invalid memory locations, even raise exceptions that are completely unrelated to the instruction being executed", so CVM guests need hardened early boot. — [Decentriq](https://decentriq.com/article/swiss-cheese-to-cheddar-securing-amd-sev-snp-early-boot)
- Intel **TDX Connect** extends TDX trust to devices (GPUs, SmartNICs, storage). It combines the CPU TEE with the device's TEE over an encrypted link with secure DMA, depends on GPU vendor partnerships (Nvidia first), and is "not immediate". — [SecurityWeek](https://www.securityweek.com/intel-tdx-connect-bridges-the-cpu-gpu-security-gap/)
- Google Cloud lists Confidential VMs and GKE nodes with **Nvidia H100 GPUs as GA** on the A3 series. — [Google Cloud blog](https://cloud.google.com/blog/products/identity-security/from-clicks-to-clusters-confidential-computing-expands-with-intel-tdx)
- **Arm CCA** is an optional Armv9.2 feature (Realm Management Extension) and may become mandatory later. — [WikiChip Fuse](https://fuse.wikichip.org/?p=5699). TF-RMM v0.1.0 was published in Nov 2022. — [TrustedFirmware](https://lists.trustedfirmware.org/archives/list/tsc@lists.trustedfirmware.org/message/V4SDSHKKT7AOYUA4AZKKSDTV6D5ZJJEP/attachment/2/attachment.html)
- Linux KVM support for Arm CCA was **still under review in 2026**. The "Support for Arm CCA in KVM" series reached v13 in March 2026, targeting RMM v2.0-bet0, and a v17 "basic plumbing for Realms" series was posted on 8 Sept 2026. — [LKML v13](https://lkml.iu.edu/hypermail/linux/kernel/2603.2/06474.html); [LWN](https://lwn.net/Articles/1093216/)

### Inferences
- For a new OS, a CVM-first design means:
  - minimal, auditable early boot;
  - every hypervisor-provided input (virtio queues, ACPI tables, CPUID and MSR values, interrupt injection) treated as untrusted and validated;
  - attestation as a first-class boot artifact (a measured, reproducible image).
- The assumption "kernel trusts hardware below it" becomes "kernel trusts only the TEE hardware and its own measured image." A small TCB becomes a selling point, which favours microkernel or Rust/verified designs.
- Device I/O in a CVM needs either bounce buffers through shared memory or TDISP-style trusted devices. Virtio is still the default I/O path in a CVM, but it runs through shared, untrusted memory. This is an inference; no primary doc on guest bounce-buffer requirements was retrieved.

### Gaps
- No confirmed list of **shipping Arm CCA (RME) silicon** as of Oct 2026, and no confirmation that the Linux KVM CCA host support was merged.
- Specific guest-OS obligations (SNP page validation, TDX #VE handling, the GHCB protocol) were not retrieved from primary docs.
- TDISP / TDX Connect GA dates are not confirmed.

---

## 4. I/O: NVMe, io_uring, kernel bypass, and "kernel off the data path"

### Takeaway
Three OSDI/SOSP papers each won or influenced the field: Arrakis and IX (both OSDI 2014 best papers) and Demikernel (SOSP 2021). They show 2× to 10× throughput gains and microsecond latency by making the kernel a control plane, with hardware virtualization and queues giving applications direct, protected device access. io_uring brought async rings into Linux but became the dominant kernel exploit vector.

### Cited Findings
- **[historical, 2014] Arrakis** (OSDI'14 best paper; Peter et al., UW, with Roscoe). The kernel is the **control plane** (naming, access control, resource limits). Applications get **direct access to virtualized I/O devices** (SR-IOV), so "most I/O operations can skip the kernel entirely" while protection is preserved. — [USENIX](https://usenix.org/node/186141); [UW news](https://news.cs.washington.edu/2014/10/06/uw-cses-arrakis-is-osdi-14-best-paper). A summary reports a Redis workload with 2-5× lower latency and 9× higher throughput than Linux; Arrakis was built on Barrelfish. — [the morning paper](https://blog.acolyer.org/2016/06/14/arrakis-the-operating-system-is-the-control-plane/)
- **[historical, 2014] IX** (OSDI'14 best paper; Belay et al., Stanford/EPFL) uses hardware virtualization to separate the kernel control plane from a network **dataplane**. The dataplane has a zero-copy API, dedicated hardware threads and queues, bounded batching, and no cross-core synchronization. Results on 10GbE:
  - up to **10× Linux and 1.9× mTCP throughput**;
  - **5.7 µs** unloaded one-way latency;
  - memcached throughput **3.6×** at a fixed p99 bound, with tail latency **>2×** lower;
  - kernel time cut from **~75% (Linux) to <10%**.
  — [Stanford MAST](https://mast.stanford.edu/pubs/ix_a_protected_dataplane_os_for_high_throughput_and_low_latency/); [paper PDF](https://pdos.csail.mit.edu/6.S081/2018/readings/osdi14-paper-belay.pdf)
- **[historical, 2021] Demikernel** (SOSP'21, Zhang et al., MSR) is a "datapath OS" architecture for heterogeneous kernel-bypass devices (DPDK, RDMA) with a portable API (PDPIX). The authors claim applications run across devices with **nanosecond-scale overhead and no code changes**, and that porting is low-effort. — [Microsoft Research](https://www.microsoft.com/en-us/research/publication/the-demikernel-datapath-os-architecture-for-microsecond-scale-datacenter-systems/); [paper PDF](https://homes.cs.washington.edu/~patelp1/papers/demikernel-sosp21.pdf)
- **[historical, 2023] io_uring security.** In Google's kCTF program, **60% of submissions exploited io_uring**, and Google paid ~$1M for io_uring bugs. Google **disabled io_uring on ChromeOS** and on production servers and blocked it for Android apps via seccomp. Docker's default seccomp profile later blocked it too. — [Wikipedia: io_uring](https://en.wikipedia.org/wiki/Io_uring); [oss-security](https://openwall.com/lists/oss-security/2023/06/17/2)
- Redox OS added an "io_uring-like API" in its Aug 2026 update, which shows the async-ring interface spreading to new OSes. — [Phoronix](https://phoronix.com/news/Redox-OS-August-2026)

### Inferences
- Async submission/completion rings are now the expected I/O ABI shape, across NVMe queues, io_uring, virtio virtqueues and RDMA QPs. A new OS can make rings its native syscall model instead of retrofitting them.
- The io_uring lesson: a ring that lets userspace drive large amounts of in-kernel code with shared memory is a large attack surface. Making the kernel side small (Arrakis/IX: the kernel only sets up protection, the device enforces it) is safer than a rich in-kernel async engine.
- The dataplane papers depend on SR-IOV/IOMMU-capable NICs. On cloud VMs that means the provider's VF driver (ENA, gVNIC, MANA; see section 7), which feeds the driver problem back in.

### Gaps
- No 2026 NVMe or PCIe 6.0 device latency or IOPS figures were retrieved.
- No current SPDK/DPDK adoption data.

---

## 5. Architecture choice: x86-64 vs AArch64 vs RISC-V; RVA23; CHERI; virtualization story

### Takeaway
x86-64 and AArch64 are both mature server targets in 2026; the four largest Arm server CPUs are shipping. RVA23 RISC-V hardware only arrived in 2026, as 8-core SBCs and a 32-core developer server, so it is a credible second target but not a performance platform. Application-class CHERI silicon still does not exist outside Arm's Morello research boards; CHERIoT microcontrollers do exist.

### Cited Findings
**RISC-V**
- The RVA23 profile was approved in **October 2024**. — [Luca Berton, RISC-V Summit Europe 2026 report](https://lucaberton.com/blog/risc-v-summit-europe-2026-bologna-highlights/) (secondary)
- In 2025 sources, no RVA23 hardware was shipping: OMG! Ubuntu in July 2025 said "no RVA23 devices are available", and an LWN comment in Nov 2025 said the same. — [OMG! Ubuntu](https://www.omgubuntu.co.uk/2025/07/ubuntu-risc-v-rva23-hardware-coming-soon); [LWN](https://lwn.net/Articles/1047322/)
- **SpacemiT K3** is one of the first RVA23 SoCs: 8 cores up to 2.4 GHz at 15-25 W. Canonical targets it for **Ubuntu 26.04 LTS**, which requires RVA23. The **Milk-V Jupiter2** mini-ITX board uses the K3 with up to 32 GB LPDDR5. — [OMG! Ubuntu](https://www.omgubuntu.co.uk/2026/02/spacemit-k3-rva23-ubuntu-26-04-lts/amp); [Hackster](https://www.hackster.io/news/milk-v-offers-risc-v-rva23-compatibility-with-the-new-multi-core-mini-itx-jupiter2-sbc-0169d0a8e5c4); [heise](https://heise.de/-11167158)
- **SiFive BigSky** (Aug 2026) is a 2U server **development** platform with **32 P870-D cores**, fully RVA23-compliant, supporting Ubuntu 26.04 LTS and RHEL 10. It is positioned for porting and validation, not volume. — [Futurum](https://futurumgroup.com/insights/sifive-bigsky-ships-the-first-risc-v-server-is-the-gpu-head-node-the-prize); [HotHardware](https://hothardware.com/news/sifive-pushes-risc-v-into-datacenters-bigsky-server-platform)
- Alibaba's **XuanTie C930** (announced March 2025) is a server-grade, out-of-order 64-bit core reported as RVA23-compatible and licensed to SoC makers. — [DigiTimes](https://www.digitimes.com/news/a20250304PD229.html)
- Krste Asanović at RISC-V Summit Europe 2026: "The server-class system is actually starting to appear, and I think that's the theme for 2026." ESWIN showed an RVA23 server CPU there. — [Luca Berton blog](https://lucaberton.com/blog/risc-v-summit-europe-2026-bologna-highlights/) (secondary)

**CHERI**
- The CHERI Alliance published the **CHERIoT 1.0** spec in Nov 2025, for microcontroller-class memory-safe compartmentalization. — [Cambridge CHERI](https://cheri.cst.cam.ac.uk/); [CHERI Alliance](https://cheri-alliance.org/category/cheri-alliance-news/page/4/)
- **SCI Semiconductor ICENI** is the first commercial CHERI chip family: a 32-bit CHERIoT-Ibex RISC-V microcontroller, slated for first availability in H2 2025. SCI cites **1-3% overhead** for recompiled C. — [eeNews Europe](https://www.eenewseurope.com/en/first-cheri-risc-v-embedded-chip-and-early-access-programme/); [CHERI Alliance: ICENI first look](https://cheri-alliance.org/iceni-first-look/)
- Arm **Morello** is still the only application-class CHERI hardware referenced. The CHERI Alliance site has a page about returning unused Morello boards, which suggests the program is winding down. COSMIC aims at a CHERI 64-bit secure enclave for application SoCs, with no date given. — [CHERI Alliance](https://cheri-alliance.org/category/cheri-alliance-news/page/2/); [Cambridge CHERI](https://cheri.cst.cam.ac.uk/)

**Arm and x86 maturity**
- See section 1: Graviton5 (GA June 2026), Vera, Cobalt 200, Venice and Clearwater Forest are all shipping or launched in 2026.

**Virtualization targets**
- **Firecracker** began as a fork of ChromeOS crosvm. It is about 50k lines of Rust, has **no emulated BIOS**, uses **virtio over MMIO (not PCI)**, and loads a kernel directly. Its devices are virtio-net, virtio-block, virtio-vsock and virtio-balloon, plus a serial console and a one-button keyboard controller used only for shutdown. Boot takes under 125 ms. — [AWS Open Source blog](https://aws.amazon.com/blogs/opensource/firecracker-open-source-secure-fast-microvm-serverless/); [LWN](https://lwn.net/Articles/775736)
- Haiku R1/beta6 (Aug 2026) added support for NetBSD's NVMM hypervisor with QEMU. — [Phoronix](https://phoronix.com/news/Haiku-R1-Beta-6). Redox got QEMU working in its Aug 2026 update, as one headline item. — [Phoronix](https://phoronix.com/news/Redox-OS-August-2026)

### Inferences
- The lowest-risk primary target in 2026 is x86-64 plus AArch64 under KVM (QEMU and Firecracker). Both have abundant cloud and bare-metal hardware, and both have SEV-SNP/TDX (x86) or emerging CCA (Arm) for confidential computing.
- RISC-V RVA23 is worth keeping portable to from day one, since RVA23 fixes the ISA baseline including vector and hypervisor. But 8-core SBCs and 32-core dev servers cannot validate the many-core design.
- CHERI can only be targeted through emulation for an application-class OS today. Designing so capabilities could map onto CHERI later is reasonable; depending on CHERI is not.

### Gaps
- No verified figures on RVA23 QEMU support level or on the CHERI-QEMU and CheriBSD state in 2026; searches did not return them.
- Tenstorrent Ascalon availability is claimed only by a low-quality source and is unverified.
- No source found on Arm CCA support in QEMU.

---

## 6. Drivers as the dominant cost, and driver-reuse strategies

### Takeaway
Drivers are the majority of a general-purpose kernel: 50-70% of Linux historically and over 60% by 2025-2026 estimates, and historically the buggiest part. Every successful small OS that runs on real hardware reuses Linux or BSD driver code through a compatibility shim: FreeBSD LinuxKPI, Genode dde_linux, rump kernels. Projects that write all drivers natively (Redox, Haiku) stay limited on hardware support.

### Cited Findings
- **[historical, 2001]** Chou et al., *An Empirical Study of Operating Systems Errors* (SOSP 2001), found that drivers make up **50% (mature releases) to 70% (new releases)** of Linux code and have **error rates up to 3-7× higher** than the rest of the kernel. — [Chou et al. PDF](https://www.read.seas.harvard.edu/~kohler/class/aosref/chou01empirical.pdf); [Berkeley summary](https://people.eecs.berkeley.edu/~fox/summaries/dependable/osbugs.html)
- **[historical, 2011]** Palix et al. (ASPLOS 2011) found that drivers/ still held the most faults, but its fault *rate* had fallen below that of other directories. — [Faults in Linux: Ten Years Later](https://faultlinux.lip6.fr)
- **[historical, 2020]** The AMD Radeon DRM driver alone was ~10% of the kernel, much of it generated register headers. — [Gigazine](https://www.gigazine.net/gsc_news/en/20201017-amd-radeon-driver-linux-10-percent)
- 2025-2026 secondary estimates put drivers/ at **over 60%** of a ~40-44 M line kernel. One Aug 2026 report gives drivers/gpu/drm/amd as **6.52 M lines, ~16%** of Linux 7.3-rc1 (~41 M lines). These are cloc counts from lower-quality sources, with totals conflicting between 41 M and 43.9 M. — [Windows News](https://windowsnews.ai/article/linux-kernel-72-439-million-lines-of-code-reveal-driver-bloat-and-security-risks.431923); [PBX Science](https://pbxscience.com/?p=22629)

**Reuse strategies in practice**
- **FreeBSD LinuxKPI** is a compatibility layer (sys/compat/linuxkpi) that runs Linux drivers "with minor modification". **drm-kmod** ports Linux DRM drivers for AMD and Intel GPUs; Nvidia is proprietary. Linux Wi-Fi drivers **iwlwifi, rtw88 and rtw89** run via linuxkpi_wlan, with iwlwifi in base. brcmfmac and ath11k were still requested as of 2025, and suspend/resume was still being worked out. A 2026 LPC abstract describes LinuxKPI covering DRM, mac80211 wireless, and "a growing set of others". — [FreeBSD wiki: LinuxKPI](https://wiki.freebsd.org/LinuxKPI); [FreeBSD status report 2025Q2](https://www.freebsd.org/status/report-2025-04-2025-06/drm-drivers); [drm-kmod](https://github.com/freebsd/drm-kmod); [LPC 2026](https://lpc.events/event/20/contributions/2413/)
- **Genode / Sculpt** reuses Linux drivers via **dde_linux**, which builds a Linux-like environment around unmodified driver code rather than porting a Linux subset. — [Genode list, 2014](https://lists.genode.org/pipermail/users/2014-April/002144.html). Sculpt OS 26.04 (Apr 30, 2026) updated its **Linux-based drivers to kernel 6.18**. Genode 26.05 added LTE, I2C HID, SOF audio, ACPI, Wi-Fi and graphics driver work. — [Genode news: Sculpt 26.04](https://genode.org/news/sculpt-os-release-26.04); [Genode 26.05](https://genode.org/news/genode-os-framework-release-26.05)
- **NetBSD rump kernels ("anykernel")** let unmodified NetBSD drivers run in a monolithic kernel or in user space on a light kernel. They have been used on Genode (dde_rump; ext2, iso9660 and FAT file systems) and on seL4. CSIRO presents them explicitly as an alternative to a virtualized Linux driver VM. — [Wikipedia: Rump kernel](https://www.wikipedia.org/wiki/Rump_kernel); [CSIRO seL4 blog](https://research.csiro.au/tsblog/using-rump-kernels-to-run-unmodified-netbsd-drivers-on-sel4); [Trustworthy Systems thesis](https://trustworthy.systems/publications/theses_public/16/McLeod:be.pdf)
- **Native-only drivers (Redox):** as of Jan 2026 Redox's own Intel GPU driver did **mode-setting only, with no acceleration**, on Kaby Lake and Tiger Lake. The April 2026 report focused on booting real hardware (ACPI and multicore boot fixes). — [Phoronix (Jan 2026)](https://phoronix.com/news/Redox-OS-Own-Intel-GPU-Driver); [Phoronix (Apr 2026)](https://phoronix.com/news/redox-os-april-2026)

### Inferences
- Writing drivers from scratch caps a new OS at the hardware its volunteers own, and GPUs are the largest single cost (the AMD DRM driver is around 10-16% of Linux alone). Viable driver strategies, roughly in order of reuse fidelity:
  1. A Linux driver VM, or WSL2-style "run the real kernel".
  2. A Linux driver-API shim such as LinuxKPI or dde_linux. It must chase upstream; Genode rebased to 6.18 in 2026.
  3. Rump kernels (NetBSD drivers), which have fewer modern devices.
  4. Virtio-only, which pushes drivers onto the host.
- Driver isolation (user-mode or compartmentalized drivers) is justified by the historical error-rate data: drivers are the largest and most error-prone part of the kernel.

### Gaps
- No primary 2026 LWN/cloc analysis of the drivers/ share; the 2025-2026 figures above are secondary.
- DDE kit (TU Dresden) current status was not found.
- No data on Haiku's driver-compatibility approach (e.g., its FreeBSD network driver layer) was retrieved.
- No source on Qubes-style or L4Linux-style "Linux driver domain" deployments in 2026.

---

## 7. Application compatibility: Linux ABI emulation vs. running Linux

### Takeaway
Re-implementing the Linux syscall ABI has repeatedly fallen short, or stayed niche, against running a real Linux kernel. WSL1 was replaced as the default by WSL2, whose stated goal was "full system call compatibility". gVisor covers ~78% of x86-64 syscalls; illumos LX was never upstreamed. Starnix and Asterinas are the current serious ABI reimplementations. HarmonyOS NEXT shows the other path: drop compatibility entirely, then rebuild an app ecosystem using state and vendor leverage.

### Cited Findings
- **WSL1 to WSL2.** Microsoft states that WSL2's "primary goals... are to increase file system performance and add full system call compatibility". WSL1 "used a translation layer that was built by the WSL team"; WSL2 ships a real Linux kernel serviced by Windows Update. Benefits cited:
  - apps like **Docker** now run;
  - kernel updates are "immediately ready for use (you don't have to wait for the WSL team to implement updates)";
  - file I/O is **up to 20× faster** unpacking a tarball and **2-5×** faster for git clone, npm install and cmake.
  WSL1 remains faster only for cross-OS file access. — [Microsoft Learn: Comparing WSL Versions](https://learn.microsoft.com/en-us/windows/wsl/compare-versions)
- **gVisor** (a Go reimplementation of Linux syscalls in the "Sentry"). Its compatibility tables list **amd64: 350 syscalls, 274 full or partial, 76 unsupported** and **arm64: 294, 250 full or partial, 44 unsupported**. That is ~78% and ~85% by simple arithmetic. gVisor itself says the syscall list "is not necessarily a good measure" of real compatibility, because unsupported calls are mostly alternatives with fallbacks. It runs in production (e.g., at Ant Group). — [gVisor compatibility](https://gvisor.dev/docs/user_guide/compatibility/); [gVisor arm64 table](https://gvisor.dev/docs/user_guide/compatibility/linux/arm64/); [gVisor at Ant](https://gvisor.dev/blog/2021/12/02/running-gvisor-in-production-at-scale-in-ant/)
- **Fuchsia Starnix** "allows for running unmodified Linux binaries on Fuchsia" by **implementing the Linux UAPI natively, not by virtualization**. RFC-0082's motivation was Android apps' native code that cannot be recompiled; a VM was rejected. It has been tested with glibc and bionic binaries. — [Fuchsia docs: Starnix](https://fuchsia.dev/docs/concepts/components/v2/starnix); [RFC-0082](https://fuchsia.googlesource.com/fuchsia/+/HEAD/docs/contribute/governance/rfcs/0082_starnix.md); [Starnix kernel README](https://fuchsia.googlesource.com/fuchsia.git/+show/refs/heads/main/src/starnix/kernel/README.md)
- **Asterinas** (USENIX ATC 2025) is a Rust "framekernel" OS with **210+ Linux syscalls**. Unsafe Rust is confined to the OSTD framework, about **14% of the codebase** (the memory-safety TCB). RFC-0002 "Asterinas NixOS" (a NixOS distro with Asterinas replacing Linux) was approved **2025-12-01**, and Verus verification work is under way with CertiK. A community post calls it "very researchy… only partial Linux compatibility". — [arXiv 2506.03876](https://arxiv.org/abs/2506.03876v1); [LWN](https://lwn.net/Articles/1022920/); [NixOS Discourse](https://discourse.nixos.org/t/asterinas-nixos-linux-alternative-with-nix-userland/73653)
- **illumos LX branded zones.** The original Solaris 10 lx brand ran an RHEL 3 userland via syscall translation **[historical]**. SmartOS keeps LX zones running modern distros (Ubuntu, Debian, Alpine, …), with **no Linux kernel modules** and some kernel interfaces missing; the docs say to use a VM for those workloads. LX **was never upstreamed to illumos**. — [SmartOS LX(7)](https://smartos.org/man/7/lx); [SmartOS wiki](https://wiki.smartos.org/lx-branded-zones/); [Wikipedia: Solaris Containers](https://en.wikipedia.org/wiki/Solaris_Containers)
- **HarmonyOS NEXT / HarmonyOS 5** (launched 22 Oct 2024; first device the Mate 70 in Nov 2024) **dropped the AOSP core and cannot run Android APKs**. Native app counts:
  - >10,000 (Sep 2024);
  - >20,000 (Jan 2025);
  - **>300,000 "apps and meta services"** (Nov 2025).
  Android apps survive only through third-party emulated containers (Easy Abroad; DroiTong/Zhuoyitong). These have missed notifications, lower resolution and file-transfer problems, and major banking, streaming and Google apps are unavailable. — [Wikipedia: HarmonyOS 5](https://en.wikipedia.org/wiki/HarmonyOS_5)
- HarmonyOS 6 is reported to have passed **80 million devices**, with a target of **100 M+ by end-2026**. Huawei 2026 figures cite >100,000 native apps "for all devices" and >400,000 for phones, with differing definitions. Distribution of non-watch NEXT apps reportedly remained limited to **mainland China** (May 2026). — [HuaweiCentral](https://www.huaweicentral.com/harmonyos-devices-phone-apps-2026/amp/) (figures via search summary; direct fetch returned 403). Counterpoint put HarmonyOS at ~5% of the global mobile OS market in Q1 2025, likely all HarmonyOS versions rather than NEXT alone. — [Wikipedia: HarmonyOS 5](https://en.wikipedia.org/wiki/HarmonyOS_5)

### Inferences
- **What worked:**
  - Running the real Linux kernel (WSL2), with zero compatibility debt and upstream improvements arriving for free.
  - Partial ABI emulation in a narrow, controlled workload: gVisor for sandboxed containers, Starnix for Google's own product binaries, LX zones for server userlands.
- **What failed or stalled:**
  - General-purpose ABI emulation as the *primary* app story. WSL1 was superseded; LX never went upstream.
  - The failure mode is the long tail: missing syscalls, /proc and /sys semantics, ioctls, and continuous upstream drift ("wait for the WSL team to implement updates").
- HarmonyOS NEXT is the only post-2000 case where a new OS without compatibility reached tens of millions of devices. Its preconditions were a top-3 phone vendor, a captive domestic market, and years of a compatibility-era OS (HarmonyOS 1-4 ran APKs) to build the installed base first. Even then, distribution stayed largely China-only.
- For a new OS in 2026: a Linux VM or "Linux-as-a-process" path gives day-one apps; a native ABI emulation layer (the Starnix/Asterinas route) can follow for tighter integration.

### Gaps
- The FreeBSD Linuxulator's current coverage was not retrieved.
- No primary Microsoft post-mortem on why WSL1 was superseded beyond the docs above.
- No 2026 status for Starnix in shipping products, e.g. whether any Android-on-Fuchsia product shipped.
- Asterinas's 2026 syscall count was not found; the 210+ figure is from 2025.

---

## 8. Case studies: new OSes since 2000 and what determined their fate

### Takeaway
New OSes since 2000 reached real users only when an owner with captive hardware and distribution shipped them: Fuchsia on Nest Hubs, HarmonyOS on Huawei phones. Volunteer and research OSes (Redox, Haiku, SerenityOS, Genode/Sculpt, Theseus) are technically alive but limited by drivers and apps. SerenityOS's most consequential output, the Ladybird browser, succeeded only after separating from the OS.

### Cited Findings
- **Fuchsia** (Google) shipped first as a quiet replacement for Cast OS on the **1st-gen Nest Hub (2021)**, then on Nest Hub Max and 2nd-gen Nest Hub. Coverage framed it as a device OS, not an Android replacement. Updates continued into late 2023 (version 16). Starnix work and RISC-V bring-up were reported in 2024. — [Android Central](https://androidcentral.com/why-google-updating-first-generation-home-hubs-fuchsia); [9to5Google](https://9to5google.com/?p=608131); [PhoneArena](https://phonearena.com/news/cast-out-fuchsia-in-on-second-gen-next-hub_id147301)
- **HarmonyOS NEXT**: see section 7 (dropped Android; >300k apps and meta-services by Nov 2025; HarmonyOS 6 at 80 M+ devices; China-centric).
- **Haiku** released R1/beta6 on **26 Aug 2026**, ~2 years after beta5 (Sept 2024) and a week before the project's 25th anniversary. It brought **Firefox**, a Go port, NVMM/QEMU virtualization and 530+ resolved tickets. Users reported a virtio-disk regression and a ThinkPad boot hang. — [Phoronix](https://phoronix.com/news/Haiku-R1-Beta-6); [AlternativeTo](https://alternativeto.net/news/2026/9/haiku-r1-beta-6-brings-firefox-and-faster-development/); [OSnews](https://osnews.com/story/145885/haiku-r1-beta6-released/)
- **Redox** (Rust microkernel) has no formal 2026 release; it reports progress monthly. 2026 work: an Intel GPU driver with mode-setting only, real-hardware boot fixes (Apr), and an io_uring-like API, NUMA and AArch64 multicore (Aug). — [Phoronix Jan 2026](https://phoronix.com/news/Redox-OS-Own-Intel-GPU-Driver); [Phoronix Apr 2026](https://phoronix.com/news/redox-os-april-2026); [Phoronix Aug 2026](https://phoronix.com/news/Redox-OS-August-2026)
- **SerenityOS / Ladybird.** On **3 June 2024** Andreas Kling forked Ladybird out of SerenityOS and stepped down as SerenityOS BDFL. His reason: SerenityOS's "no third-party code" policy blocked dependencies such as libjpeg and ffmpeg. Ladybird now targets **Linux and macOS**, dropping SerenityOS, and the Ladybird Browser Initiative non-profit launched with **$1 M** from Chris Wanstrath. — [heise](https://heise.de/-9773962); [LWN](https://lwn.net/Articles/976822/); [Simon Willison](https://simonwillison.net/2024/Jul/1/the-ladybird-browser-initiative)
- **Genode / Sculpt OS** is active and commercially backed by Genode Labs. Sculpt 26.04 (Apr 2026) exposed its configuration model for live rewiring and updated to Linux 6.18 drivers. Genode 26.05 (May 2026) moved all repos and 5,800+ issues from GitHub to Codeberg. — [Genode: Sculpt 26.04](https://genode.org/news/sculpt-os-release-26.04); [Phoronix](https://phoronix.com/news/genode-os-26.05-released)
- **[historical, 2020] Theseus** (OSDI 2020, Rice/Yale) is a Rust OS of many tiny cells built to eliminate "state spill" through "intralingual" design (compiler-enforced OS invariants), enabling live evolution and fault recovery. It remained a research system; a 2023 follow-up combines type systems with formal verification. — [USENIX OSDI'20](https://www.usenix.org/conference/osdi20/presentation/boos); [The Register](https://www.theregister.com/2021/01/14/rust_os_theseus/); [Theseus papers](https://www.theseus-os.com/Theseus/book/misc/papers_presentations.html)
- **Plan 9 [historical]**: ~90% of effort reportedly went to implementing standards (see section 2). — [FOSDEM 2005 slides](https://plan9.io/sources/contrib/uriel/slides/fosdem2005/slides.ms)
- **illumos**: see section 7. LX Linux emulation survives in SmartOS but was never upstreamed. — [SmartOS wiki](https://wiki.smartos.org/lx-branded-zones/)

### Inferences
- Success factors visible in these cases:
  1. **A captive hardware target plus a distribution channel.** Google controlled the Nest Hub; Huawei controlled its phones and benefited from a national policy push.
  2. **A narrow first role.** Fuchsia replaced Cast OS on a smart display, not Android on phones.
  3. **Compatibility first, then the native ecosystem.** HarmonyOS 1-4 ran APKs before NEXT dropped them.
  4. **A browser.** Haiku's beta6 headline was Firefox. Ladybird had to leave SerenityOS to become viable, which shows that a modern web engine is beyond a single hobby OS's scope.
- Failure and stall factors:
  - Self-written drivers (Redox GPU mode-setting only after ~10 years).
  - Purity policies blocking reuse (SerenityOS's no-third-party-code rule).
  - Volunteer-scale release cadence (Haiku: ~2 years between betas).
- Genode is the most interesting "survivor" model for a security-first OS. It is commercially funded niche infrastructure built on Linux driver reuse, with no attempt at mass adoption.

### Gaps
- No 2026 news on Fuchsia's organizational status (layoffs, scope) was found.
- 9front and other Plan 9 forks were not researched.
- SerenityOS's 2025-2026 status after the split was not found.
- No adoption numbers (users, installs) exist for Redox, Haiku or Sculpt.

---

## 9. Virtio and cloud VMs as the minimal hardware target

### Takeaway
"Boot on virtio first" is credible for QEMU/KVM, Firecracker, Cloud Hypervisor-class microVMs and self-managed KVM, which together form a tiny, stable device model. It does **not** cover the newest instances on the big public clouds: Google's 3rd-gen and later machines accept only gVNIC, and AWS Nitro requires NVMe and ENA drivers. A cloud-native new OS therefore needs, at minimum, virtio plus NVMe plus one or more vendor NIC drivers.

### Cited Findings
- Firecracker's whole device model is virtio-net, virtio-block, virtio-vsock and virtio-balloon (over MMIO), plus serial and a one-button i8042, with no BIOS and a direct kernel load. That is ~50k lines of Rust and <125 ms boot. — [AWS Open Source blog](https://aws.amazon.com/blogs/opensource/firecracker-open-source-secure-fast-microvm-serverless/); [LWN](https://lwn.net/Articles/775736)
- **Google Cloud:** "Third generation and later machine series, excluding bare metal instances, support only gVNIC" for the virtual NIC. Images must declare the GVNIC guest-OS feature or C3 deployment fails; virtio-net remains only on older series. — [Google Cloud docs: Using gVNIC](https://docs.cloud.google.com/compute/docs/networking/using-gvnic); [Check Point community thread](https://community.checkpoint.com/t5/Cloud-Firewall/Does-checkpoint-support-the-C3-Machine-Type-in-GCP/td-p/234988)
- **AWS Nitro:** converting a VM to a Nitro instance type requires the **NVMe and ENA drivers** in the guest. — [Commvault documentation](https://documentation.commvault.com/v11/software/preparing_source_vm_for_conversion_to_amazon_ec2_instance.html) (secondary; AWS's own doc not retrieved)
- Haiku beta6 users reported a **virtio disk regression** that left systems unbootable. Even virtio-first targets need continuous testing. — [OSnews](https://osnews.com/story/145885/haiku-r1-beta6-released/)

### Inferences
- A staged plan is consistent with the evidence:
  1. Use QEMU/KVM with virtio (PCI and MMIO) for development, CI and Firecracker microVMs. This needs about six device types and no firmware beyond direct boot or UEFI.
  2. Add NVMe, an easy and standardized spec, which covers AWS EBS and local SSDs on most clouds and bare metal.
  3. Add vendor NICs: ENA, gVNIC and Azure's NIC, or run a Linux driver VM.
  4. Add confidential-VM variants (SEV-SNP and TDX guests on the same virtio/NVMe set).
- Virtio-first also matches the confidential-computing direction (section 3): the device set a CVM guest sees is small, paravirtual and must be treated as untrusted anyway.
- The strategy postpones but does not remove the driver problem (section 6) for bare metal, desktops and GPUs.

### Gaps
- Azure's guest NIC/storage requirements (MANA, NetVSC/StorVSC, NVMe on newer VM sizes) were not retrieved.
- AWS's primary doc on Nitro driver requirements was not fetched.
- Whether any major cloud offers a pure-virtio *confidential* VM shape was not verified.
- Cloud Hypervisor's device model was not researched.
