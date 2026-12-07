# Zero-Escape Agent Sandboxes (Firecracker MicroVMs, gVisor, Bubblewrap/NsJail, WebAssembly WASI)

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`26` Tools & Controls)](../data/mcp-and-agent-security-catalog.csv) · [🛡️ Companion: `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

Defense-in-depth engineering controls for **Model Context Protocol (`MCP`)** servers, database-connected agents, and high-stakes autonomous workflows—prioritizing deterministic pre-execution verification (`0%` jailbreak bypass) over probabilistic prompt warnings.

---

| Tool / Control | Primary Threat Mitigated | Technical Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[Firecracker MicroVMs](https://github.com/firecracker-microvm/firecracker)** | Container kernel escape from untrusted agent-generated Python/Bash code | Rust KVM hardware-virtualized microVMs booting in ~125 ms with minimal device model | `Apache-2.0` |
| **[gVisor (runsc)](https://github.com/google/gvisor)** | Host Linux syscall exploitation inside Docker/Kubernetes agent pods | User-space application kernel intercepting guest syscalls in Go | `Apache-2.0` |
| **[Bubblewrap (bwrap) & NsJail](https://github.com/google/nsjail)** | Filesystem overwrite, `/proc` snooping & unauthorized outbound network egress | Unprivileged Linux user/mount/net namespaces + `seccomp-bpf` syscall filters | `Apache-2.0` |
| **[Wasmtime & Extism (WASI MCP Plugins)](https://github.com/bytecodealliance/wasmtime)** | Arbitrary host FS/socket access by third-party MCP tools | Capability-based WebAssembly (`WASI`) linear-memory isolation (zero ambient authority) | `Apache-2.0` |
| **[E2B Open-Source Sandbox](https://github.com/e2b-dev/E2B)** | RCE on production application servers during code-interpreter runs | Firecracker-backed ephemeral sandboxes for AI code/browser execution | `Apache-2.0` |
