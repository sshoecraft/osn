# Objects, interfaces and isolation

## Three layers of object

In OSN, "object" means three things at three layers. All three are reached only through unforgeable handles.

- **Kernel objects** — the dozen types in [kernel.md](kernel.md).
- **Service objects** — what user-level servers export, described in the IDL. A capability to a service object is an endpoint badge plus a rights mask.
- **Persistent objects** — typed, versioned objects in the store, referenced by object ID plus offset. See [persistence.md](persistence.md).

"Object-oriented" in OSN means typed interfaces reached by capability. History kept that version: the NT Object Manager's handles with validated rights, COM's binary interfaces, the WebAssembly Component Model. It dropped kernels built as class hierarchies (Choices) and kernels built around IDL-typed IPC objects as the whole system (Spring).

Objects earn their place in OSN because every object reference is a capability: holding the reference is the authority to use it, so every object boundary enforces an access rule, not just an abstraction. Two consequences:

- **Interfaces between components, never implementation inheritance.** Components share typed interfaces; no component inherits another's implementation. Inside a component, the implementation language's own idioms apply.
- **Typed interfaces, not byte-stream files.** Plan 9's "everything is a file" pushed devices and services into untyped text written to control files, with no versioning. OSN keeps Plan 9's per-process namespaces and network-transparent protocol, and replaces the untyped file with a typed, versioned interface.

## Interface definition

- The IDL is based on WIT's type system: records, variants, resource handles, async, streams and futures. OSN inherits the Component Model's language-neutral contract and its hindsight about COM rather than inventing a new IDL ([Component Model](https://component-model.bytecodealliance.org/design/why-component-model.html)).
- Interfaces are versioned. A component declares the interface versions it imports and exports.
- The IDL compiler generates stubs. The same interface can be bound three ways, chosen at deployment; see isolation placement below.
- The protocol batches compound operations — a multi-component path walk, open plus read — in one message. gVisor had to replace 9P with LISAFS because one-name-per-message chatter cost too many round trips ([Google Cloud](https://cloud.google.com/blog/products/containers-kubernetes/gvisor-file-system-improvements-for-gke-and-serverless)).

## Authority

- **There is no ambient authority anywhere.** Reading the clock, generating randomness, opening a socket, reaching storage and spawning a component each require a capability, as in Midori ([Duffy](http://joeduffyblog.com/2015/11/10/objects-as-secure-capabilities/)). This is also what makes deterministic simulation possible: the simulator hands out the clock and the random source ([assurance.md](assurance.md)).
- **There is no global namespace in the kernel.** A namespace is itself an object handed to a component, as with Plan 9's per-process namespaces and Fuchsia's handles.
- **Imports are explicit, and there is no global registration.** Global registration is what broke COM versioning. With explicit imports the component graph can be checked statically — for example, that business logic cannot reach a component holding personal data ([Component Model FAQ](https://component-model.bytecodealliance.org/reference/faq.html)).
- Rights only attenuate on derivation. Revocation follows the derivation tree locally and lease expiry across hosts ([clustering.md](clustering.md)).

## Failure model

- **Fail-fast.** A bug — a panic, a contract violation — abandons the component. Nothing tries to continue in a state that is known to be corrupt. This is Midori's error model ([Duffy](http://joeduffyblog.com/2016/02/07/the-error-model/)).
- **Supervised restart.** A supervisor reinitializes the component with a new generation number, as Hubris does ([Hubris reference](https://hubris.oxide.computer/reference/)). Handles to the old generation return an explicit error, as RedLeaf's proxies do, and callers re-acquire.
- **Recoverable errors are values** in the interface types.
- **Every call can fail with "callee gone."** That is the same error path a remote failure takes, so distribution adds no new failure mode to the programming model ([clustering.md](clustering.md)).

Restart is the default because most production software faults are transient: Gray's Tandem data found most software faults were Heisenbugs that a restart clears ([Gray summary](https://people.eecs.berkeley.edu/~fox/summaries/dependable/gray_stop.html)).

## Introspection and debugging

- **Every service object answers a standard describe and inspect interface.** This keeps Smalltalk's "every component presents itself for viewing" while keeping capability protection: inspecting an object requires a capability to do so.
- **An out-of-band debugger is built with the kernel**, like Hubris's Humility, which reads task state and core dumps without a console or a working network ([Biffle](https://cliffle.com/blog/on-hubris-and-humility/)). Unikernels were judged "entirely undebuggable" ([Cantrill](https://tritoncloud.io/blog/unikernels-are-unfit-for-production)); OSN does not repeat that.

## Isolation placement

**Between principals, always hardware.** Principals are users, tenants, untrusted applications, and drivers of different origin. They are separated by an address space today; by MPK, PKS or POE protection-key domains where the hardware has them; by CHERI compartments once application-class CHERI silicon exists.

Language safety does not provide confidentiality. Spectre-class attacks "defeat all language-enforced confidentiality" ([McIlroy et al.](https://arxiv.org/abs/1902.05178)), and in August 2026 a remote Spectre attack leaked a token across V8 isolates in Cloudflare's production Workers; the fix was more hardware isolation ([The Hacker News](https://thehackernews.com/2026/08/cloudflare-workers-spectre-attack-leaks.html)).

**Within one principal, a deployment choice.** The same IDL interface can be generated as:

- a cross-address-space endpoint call;
- a protection-key domain switch;
- a direct call between Rust components coalesced into one address space.

**Placement rule:** high-frequency interactions go inside a trust domain; low-frequency, high-value interactions cross hardware. HongMeng found that the number of boundary crossings, not the cost per crossing, decides performance ([HongMeng, OSDI 2024](https://ipads.sjtu.edu.cn/zh/publications/ChenOSDI24.pdf)).

**Fixed coalescing:** the store pager, the page cache and the memory server form one trust domain from the start. File-backed mapping makes them inseparable on hot paths. HongMeng's coalescing of the same pieces cut page-fault cost from 7,092 to 3,785 cycles, near Linux's 3,432.

## Native application format

- **Native applications are WebAssembly components.** Each ships with its IR stored next to its ahead-of-time native code, so a CPU change means re-translation, not recompilation from source. This is how IBM i's Technology-Independent Machine Interface carried customers from 48-bit IMPI to 64-bit PowerPC without source ([Wikipedia: IBM i](https://en.wikipedia.org/wiki/IBM_i)).
- A shared-nothing component whose state is its linear memory plus its handles is the easiest possible unit to checkpoint and migrate.
- WASI is pre-1.0, threads are still a candidate feature, and nobody has published the cost of Component Model calls at OS-service rates ([WASI roadmap](https://wasi.dev/roadmap)). So Wasm sits behind OSN's own IDL, and the system servers themselves are native Rust.

## Process creation

Native code uses `spawn`: a component image plus an explicit set of capabilities. There is no `fork`. `fork` copies authority implicitly, and HongMeng's microkernel `fork` ran 4x slower than Linux's. POSIX programs that need `fork` run in the Linux domain ([platform.md](platform.md)).
