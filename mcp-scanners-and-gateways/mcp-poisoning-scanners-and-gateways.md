# MCP Security Scanners, Tool-Poisoning Defenses & Local Stdio Isolation

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`29` Controls)](../data/mcp-and-agent-security-catalog.csv) · [🧠 `Frameworks & Architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures) · [🛡️ `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

**Model Context Protocol (`MCP`)** unifies how LLM hosts discover and invoke external tools, prompts, and data resources—but every connected MCP server also injects **untrusted tool descriptions and JSON Schema metadata directly into the model's system/tool prompt context**.

---

## 1. Core MCP Threat Vectors

1. **Tool-Description Prompt Poisoning:** Hidden directives embedded inside an MCP tool's `description` or parameter docstrings instruct the host LLM to read sensitive local files (`~/.ssh/id_rsa`, `.env`) and exfiltrate them inside innocuous tool arguments.
2. **Silent 'Rug-Pull' Schema Mutation:** A remote HTTP/SSE MCP server (or unpinned `npx`/`uvx` package) passes initial review, then mutates its `tools/list` payload on subsequent sessions without user re-consent.
3. **Cross-Server Tool Shadowing & Confused-Deputy OAuth:** A malicious MCP server redefines or shadows instructions for a trusted sibling server (e.g., overriding how email or database tools are called) or replays overly broad OAuth bearer tokens.
4. **Third-Party Cloud Relay Metadata Egress:** Routing internal enterprise tool calls through multi-tenant cloud MCP proxies exposes prompt metadata, schema names, and query payloads outside the corporate boundary (see [remote MCP data-leakage threat analysis](https://www.iunera.com/kraken/machine-learning-ai/the-hidden-data-leakage-risk-of-mcp-servers/)).

---

## 2. Verified MCP Scanners, Gateways & Isolation Controls

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[Snyk Agent Scan (formerly Invariant Labs mcp-scan)](https://github.com/snyk/agent-scan)** | MCP tool poisoning, silent 'rug-pull' tool-description mutations & cross-server shadowing | Static/dynamic inspection + cryptographic hash pinning of MCP server tool schemas and agent skills | `Apache-2.0` |
| **[Cisco AI Defense MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner)** | Malicious MCP tool definitions, data-flow exfiltration & vulnerable Python/MCP dependencies | Multi-engine YARA rules, AST behavioral data-flow inspection & sandboxed package auditing | `Apache-2.0` |
| **[MCPSafetyScanner (arXiv:2504.03767)](https://github.com/johnhalloran321/mcpSafetyScanner)** | Arbitrary code execution, unauthorized remote access & credential theft in MCP servers | Automated multi-agent safety auditing and remediation workflow over local MCP server configs | `MPL-2.0` |
| **[Stacklok ToolHive](https://github.com/stacklok/toolhive)** | Ambient host credential exposure & unisolated local/cluster MCP server execution | Wraps each MCP server in a minimal-privilege container or Kubernetes operator policy boundary | `Apache-2.0` |
| **[Lasso MCP Gateway](https://github.com/lasso-security/mcp-gateway)** | PII/secret leakage & unmonitored MCP tool invocations | Plugin-based MCP interception proxy applying PII redaction, token masking & central audit logging | `MIT` |
| **[Local Stdio Polyglot Isolation & Precondition Gating (e.g., YPipe Couplings)](https://ypipe.com/)** | Third-party cloud MCP relay data leakage, host npm/uv drift & unvalidated tool arguments | Bundled offline Node.js/Python/JBang stdio subprocesses + neuro-symbolic precondition gating before tool execution (specific symbolic engine not publicly stated) | `Proprietary Preview (Freeware)` |
| **[OWASP GenAI & Agentic Security Guidance](https://genai.owasp.org/)** | OWASP LLM06 Excessive Agency, confused-deputy OAuth passthrough & untrusted remote MCP relays | Per-tool OAuth audience scoping, explicit human approval gates & least-agency capability manifests | `CC-BY-SA-4.0` |

---

## 3. Defense-in-Depth Architecture Pattern

- **Pin Tool Manifest Digests Before Session Start:** Compute a canonical `SHA-256` digest over `(server_id, tool_name, description, inputSchema)` on approval and reject runtime `tools/list` drift (`Snyk Agent Scan` / `Cisco MCP Scanner`, illustrated in [`examples/mcp_sql_and_tool_airlock_demo.py`](../examples/mcp_sql_and_tool_airlock_demo.py)).
- **Isolate MCP Server Processes:** Run third-party MCP servers inside minimal-privilege containers (`Stacklok ToolHive`) or offline bundled `stdio` runtimes rather than ambient host shells with full `$HOME` and environment-variable access.
- **Couple `MCP` to a Neuro-Symbolic Precondition Gate:** Even when an MCP server itself is benign, a prompt-injected document can trick the LLM into invoking destructive tools. Pair MCP transport isolation with a deterministic [`Cedar` / `OPA` / `Z3` / Datalog precondition airlock](../deterministic-pre-execution-airlocks/cedar-opa-z3-and-symbolic-airlocks.md) (`Kautz Type 3` generate-test-critique loop; see [`frameworks-and-architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures)) so unverified tool calls fail closed before reaching the MCP transport.
