# MCP Security Scanners, Tool-Poisoning Defenses & Local Stdio Isolation

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`26` Tools & Controls)](../data/mcp-and-agent-security-catalog.csv) · [🛡️ Companion: `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

Defense-in-depth engineering controls for **Model Context Protocol (`MCP`)** servers, database-connected agents, and high-stakes autonomous workflows—prioritizing deterministic pre-execution verification (`0%` jailbreak bypass) over probabilistic prompt warnings.

---

| Tool / Control | Primary Threat Mitigated | Technical Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[mcp-scan (Invariant Labs)](https://github.com/invariantlabs-ai/mcp-scan)** | MCP tool poisoning, silent 'rug-pull' tool-description mutations & cross-server shadowing | Static/dynamic inspection + hash pinning of MCP server tool schemas | `Apache-2.0` |
| **[MCPSafetyScanner](https://github.com/johannes-hage/mcpsafetyscanner)** | Over-privileged local file/shell MCP servers & credential exfiltration | Automated auditing of MCP server capabilities & env-var exposure | `MIT` |
| **[Lasso MCP Gateway](https://github.com/lasso-security/mcp-gateway)** | PII/secret leakage & unauthenticated MCP tool calls | Interception proxy applying PII redaction, token masking & audit logging across MCP traffic | `MIT` |
| **[Bundled Local Stdio MCP Isolation (YPipe Couplings)](https://ypipe.com/)** | Cloud MCP data-retention leaks, npm/pip supply-chain drift & small-model tool loops | Air-gapped bundled Node/Python/Java runtimes + symbolic schema precondition gating | `On-Premise` |
| **[OWASP MCP Security Checklist](https://genai.owasp.org/)** | Confused-deputy OAuth token passthrough & untrusted SSE servers | Per-tool OAuth audience scoping, human-in-the-loop approval & signed server manifests | `CC-BY-SA-4.0` |
