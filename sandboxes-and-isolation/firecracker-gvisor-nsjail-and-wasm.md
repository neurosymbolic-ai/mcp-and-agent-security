# Zero-Escape Agent Execution Sandboxes (`Firecracker`, `gVisor`, `NsJail`, `Bubblewrap`, `WASI`, `E2B`)

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`29` Controls)](../data/mcp-and-agent-security-catalog.csv) · [🧠 `Frameworks & Architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures) · [🛡️ `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

Whenever an agent synthesizes Python/Bash scripts, parses untrusted binary PDFs/archives, or loads third-party `MCP` plugins, **standard Docker containers sharing the host Linux kernel are not a strong enough multi-tenant security boundary** against kernel-syscall privilege escalation.

---

## 1. Verified Hardware, Syscall & Capability Sandboxes

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[Firecracker MicroVMs](https://github.com/firecracker-microvm/firecracker)** | Container kernel escape from untrusted agent-generated Python/Bash/C++ code | Rust KVM hardware-virtualized microVMs booting in ~125 ms with a minimal virtual device model | `Apache-2.0` |
| **[gVisor (runsc)](https://github.com/gvisor/gvisor)** | Host Linux kernel syscall exploitation inside Docker/Kubernetes agent pods | User-space application kernel written in Go intercepting and emulating guest syscalls | `Apache-2.0` |
| **[NsJail & Bubblewrap (bwrap)](https://github.com/google/nsjail)** | Filesystem overwrite, /proc snooping & unauthorized outbound network egress in local tool runs | Unprivileged Linux user/mount/net/PID namespaces, cgroups & seccomp-bpf syscall filters | `Apache-2.0 / LGPL-2.0+` |
| **[Wasmtime & Extism (WASI MCP Plugins)](https://github.com/bytecodealliance/wasmtime)** | Arbitrary host filesystem or socket access by third-party MCP tool plugins | Capability-based WebAssembly (WASI) linear-memory sandbox with zero ambient host authority | `Apache-2.0 / BSD-3-Clause` |
| **[E2B Open-Source Sandbox](https://github.com/e2b-dev/E2B)** | Remote code execution (RCE) on host application servers during agent code-interpreter sessions | Firecracker-backed ephemeral VM sandboxes purpose-built for AI code and browser execution | `Apache-2.0` |

---

## 2. Selecting the Right Isolation Boundary

| Workload Type | Recommended Sandbox | Isolation Boundary & Startup Overhead |
| :--- | :--- | :--- |
| **Untrusted LLM-generated Python / Bash / C++ execution** | **`Firecracker`** or **`E2B`** | Hardware KVM hypervisor boundary per session (`~125 ms` microVM boot; dedicated guest kernel) |
| **Kubernetes agent & tool pods on shared Linux nodes** | **`gVisor (`runsc`)`** | User-space Go application kernel intercepting Linux syscalls without full VM image management |
| **Single-host CLI tool subprocesses on Linux** | **`NsJail`** (`Apache-2.0`) or **`Bubblewrap`** (`LGPL-2.0+`) | Unprivileged user/mount/PID/network namespaces (`CLONE_NEWNET` offline airlock) + `seccomp-bpf` |
| **Deterministic polyglot `MCP` plugins** | **`Wasmtime` / `Extism` (`WASI`)** | Sub-millisecond WebAssembly linear-memory isolation; zero filesystem/network access unless explicitly injected as a WASI capability |

---

## 3. Hardening Checklist for Sandboxed Agent Tools

- **Default `CLONE_NEWNET` / Zero Outbound Egress:** Disable all outbound network sockets inside code-interpreter sandboxes so an indirect prompt injection cannot `curl` or DNS-tunnel secrets to an attacker-controlled domain.
- **Ephemeral Scratch Mounts Only:** Mount workspace inputs read-only and wipe tmpfs scratch volumes after every task turn.
- **Licensing Note for Embedded Products:** Note that `NsJail` (`google/nsjail`), `Firecracker`, `gVisor`, and `Wasmtime` carry `Apache-2.0` licenses, whereas `Bubblewrap` (`containers/bubblewrap`) is licensed under `LGPL-2.0-or-later` and `Extism` under `BSD-3-Clause`.
