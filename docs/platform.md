# Platform: hardware targets, drivers and compatibility

## Hardware targets

- **First: x86-64 and AArch64 as KVM guests.** QEMU for development; Firecracker-class microVMs for deployment. Firecracker's whole device model is virtio-net, virtio-block, virtio-vsock, virtio-balloon, a serial port and a one-button keyboard controller, with boot under 125 ms ([AWS](https://aws.amazon.com/blogs/opensource/firecracker-open-source-secure-fast-microvm-serverless/)). That gives OSN real cores and real clusters without a driver backlog.
- **Confidential-VM ready from the start.** Under AMD SEV-SNP the host is trusted only for availability ([AMD](https://www.amd.com/content/dam/amd/en/documents/developer/lss-snp-attestation.pdf)), and a hostile hypervisor can "report fake devices, invalid memory locations" ([Decentriq](https://decentriq.com/article/swiss-cheese-to-cheddar-securing-amd-sev-snp-early-boot)). So every host-provided input is validated, and the image is small, measured and reproducible — something a proved 10k-line kernel can actually deliver.
- **Next: NVMe, then public-cloud NICs.** Virtio alone does not reach the newest cloud instances: Google's third-generation and later machine series accept only gVNIC ([Google Cloud](https://docs.cloud.google.com/compute/docs/networking/using-gvnic)), and AWS Nitro guests need NVMe and ENA.
- **RISC-V RVA23 in CI under emulation from the start**, to keep the code portable. Real RVA23 silicon is still 8-core boards and a 32-core development server, too small to validate the many-core design.
- **CHERI is a future backend** for the compartment abstraction in [objects.md](objects.md), never an assumption. In 2026 its only silicon is microcontroller-class ([cheriot.org](https://cheriot.org/silicon/2026/03/04/cheriot-first-silicon.html)).

## Drivers

- **Native, in user space:** virtio devices and NVMe.
- **Everything else comes from a Linux driver domain** — a real Linux kernel in its own domain, exposing devices to OSN over channels. Native "twin" data-plane drivers are written only for devices proven hot, as HongMeng did.
- **Every driver is restartable without a reboot**, under the supervised-restart failure model ([objects.md](objects.md)).

Why: drivers were 50–70% of Linux, with error rates 3–7x the rest of the kernel ([Chou et al., SOSP 2001](https://www.read.seas.harvard.edu/~kohler/class/aosref/chou01empirical.pdf)). HongMeng estimated rewriting the 700+ Linux drivers a phone needs at more than 5,000 person-years. After about a decade, Redox's own Intel GPU driver does mode-setting only. AI authorship does not change this: even if agents could produce hundreds of drivers, the security data says they would be the least trustworthy code in the system ([assurance.md](assurance.md)). Reuse plus isolation wins.

## Linux compatibility: a box, not an emulation layer

- **A real Linux kernel runs as a domain.** On bare metal or self-managed KVM, OSN's VMM hosts it. Where nested virtualization is unavailable, Linux runs as a sibling VM reached over the cluster transport ([clustering.md](clustering.md)).
- Linux applications reach OSN services through capability-mediated interfaces.
- A native Linux ABI personality, in the style of Fuchsia's Starnix, comes only when specific workloads justify it.
- The root task reserves the hook for the Linux domain from the start, so it is never bolted on.

Why: Microsoft replaced WSL1's system-call translation with a real Linux kernel to get "full system call compatibility," and file operations got up to 20x faster ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/wsl/compare-versions)). gVisor, after years of work, covers 274 of 350 x86-64 system calls ([gVisor](https://gvisor.dev/docs/user_guide/compatibility/)). HongMeng's rule is "compatible first, then nativize gradually" ([HongMeng, OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)).

## Rejected alternatives

- **Writing native drivers for real hardware up front.** The cost is in person-millennia and the result would be the buggiest code in the system.
- **Linux system-call emulation as the primary compatibility path.** WSL1 is the cautionary tale; a real kernel in a box is both more compatible and faster.
- **Bare metal first.** Cloud and microVM guests give real cores, real clusters and confidential computing with six virtual devices.
