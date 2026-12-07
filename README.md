# MCP & AI Agent Security Directory — Scanners, Sandboxes, Safe Text-to-SQL & Symbolic Airlocks [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Connecting autonomous LLM agents and **Model Context Protocol (`MCP`)** servers to corporate SQL databases, shells, and cloud APIs introduces severe attack surfaces: **MCP tool poisoning, silent 'rug-pull' schema mutations, indirect prompt injection, cross-tenant SQL exfiltration, and `OWASP LLM06` Excessive Agency**.

Because probabilistic *'LLM-as-a-Guardrail'* filters can always be jailbroken (`>0%` bypass), production security requires **deterministic OS sandboxes, database-kernel `RLS`, and formal pre-execution symbolic airlocks (`Cedar`, `OPA`, `Z3`, `SHACL`)**.

> **🧭 Quick Navigation:**
> - **🌐 Filterable Security Matrix (GitHub Pages):** [neurosymbolic-ai.github.io/mcp-and-agent-security](https://neurosymbolic-ai.github.io/mcp-and-agent-security/)
> - **📊 Full CSV (`26` Tools & Controls):** [`data/mcp-and-agent-security-catalog.csv`](data/mcp-and-agent-security-catalog.csv)
> - **🐍 Runnable MCP & SQL Airlock Demo:** [`examples/mcp_sql_and_tool_airlock_demo.py`](examples/mcp_sql_and_tool_airlock_demo.py) (`python3 examples/mcp_sql_and_tool_airlock_demo.py`)
> - **🔗 Companion Repositories:** [`world-ai-observatory/sovereign-and-onprem-ai`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai) · [`neurosymbolic-ai/frameworks-and-architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures) · [`neurosymbolic-ai/symbolic-ai-engines`](https://github.com/neurosymbolic-ai/symbolic-ai-engines) · [`neurosymbolic-ai/ontologies-and-schemas`](https://github.com/neurosymbolic-ai/ontologies-and-schemas)

---

## List 1. MCP Scanners & Gateways ([Deep-Dive Guide →](mcp-scanners-and-gateways/mcp-poisoning-scanners-and-gateways.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[mcp-scan (Invariant Labs)](https://github.com/invariantlabs-ai/mcp-scan)** | MCP tool poisoning, silent 'rug-pull' tool-description mutations & cross-server shadowing | Static/dynamic inspection + hash pinning of MCP server tool schemas | `Apache-2.0` |
| **[MCPSafetyScanner](https://github.com/johannes-hage/mcpsafetyscanner)** | Over-privileged local file/shell MCP servers & credential exfiltration | Automated auditing of MCP server capabilities & env-var exposure | `MIT` |
| **[Lasso MCP Gateway](https://github.com/lasso-security/mcp-gateway)** | PII/secret leakage & unauthenticated MCP tool calls | Interception proxy applying PII redaction, token masking & audit logging across MCP traffic | `MIT` |
| **[Bundled Local Stdio MCP Isolation (YPipe Couplings)](https://ypipe.com/)** | Cloud MCP data-retention leaks, npm/pip supply-chain drift & small-model tool loops | Air-gapped bundled Node/Python/Java runtimes + symbolic schema precondition gating | `On-Premise` |
| **[OWASP MCP Security Checklist](https://genai.owasp.org/)** | Confused-deputy OAuth token passthrough & untrusted SSE servers | Per-tool OAuth audience scoping, human-in-the-loop approval & signed server manifests | `CC-BY-SA-4.0` |

---

## List 2. Red-Teaming & Injection Scanners ([Deep-Dive Guide →](prompt-injection-and-red-teaming/garak-pyrit-promptfoo-and-scanners.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[garak (NVIDIA)](https://github.com/NVIDIA/garak)** | Direct/indirect prompt injection, encoding bypasses, data leakage & jailbreaks | Automated multi-probe LLM vulnerability scanner for CI/CD pipelines | `Apache-2.0` |
| **[PyRIT (Microsoft)](https://github.com/Azure/PyRIT)** | Multi-turn agentic jailbreaks & multimodal indirect prompt injection | Python Risk Identification Toolkit orchestrating automated red-team campaigns | `MIT` |
| **[Promptfoo Red-Team CI](https://github.com/promptfoo/promptfoo)** | BOLA/BFLA authorization bypass, SQL/shell injection & SSRF in AI agents | Declarative YAML red-team assertions integrated into GitHub Actions | `MIT` |
| **[Giskard](https://github.com/Giskard-AI/giskard)** | RAG hallucination, sycophancy, stereotyping & prompt injection | Local Python test suite & EU AI Act compliance report generator | `Apache-2.0` |
| **[Purple Llama CyberSecEval](https://github.com/meta-llama/PurpleLlama)** | Insecure code generation, cyberattack assistance & interpreter abuse | Benchmark + LlamaFirewall / PromptGuard classifier baselines | `MIT / Open` |
| **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** | Secret/API-key exfiltration, malicious URLs & prompt injection | In-process input/output sanitizers & regex/DeBERTa scanners | `MIT` |

---

## List 3. Code & Agent OS Sandboxes ([Deep-Dive Guide →](sandboxes-and-isolation/firecracker-gvisor-nsjail-and-wasm.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[Firecracker MicroVMs](https://github.com/firecracker-microvm/firecracker)** | Container kernel escape from untrusted agent-generated Python/Bash code | Rust KVM hardware-virtualized microVMs booting in ~125 ms with minimal device model | `Apache-2.0` |
| **[gVisor (runsc)](https://github.com/google/gvisor)** | Host Linux syscall exploitation inside Docker/Kubernetes agent pods | User-space application kernel intercepting guest syscalls in Go | `Apache-2.0` |
| **[Bubblewrap (bwrap) & NsJail](https://github.com/google/nsjail)** | Filesystem overwrite, `/proc` snooping & unauthorized outbound network egress | Unprivileged Linux user/mount/net namespaces + `seccomp-bpf` syscall filters | `Apache-2.0` |
| **[Wasmtime & Extism (WASI MCP Plugins)](https://github.com/bytecodealliance/wasmtime)** | Arbitrary host FS/socket access by third-party MCP tools | Capability-based WebAssembly (`WASI`) linear-memory isolation (zero ambient authority) | `Apache-2.0` |
| **[E2B Open-Source Sandbox](https://github.com/e2b-dev/E2B)** | RCE on production application servers during code-interpreter runs | Firecracker-backed ephemeral sandboxes for AI code/browser execution | `Apache-2.0` |

---

## List 4. Safe Text-to-SQL & DB RBAC ([Deep-Dive Guide →](safe-text-to-sql-and-rbac/sql-ast-allowlisting-and-postgres-rls.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[SQLGlot AST Allowlisting & Rewriting](https://github.com/tobymao/sqlglot)** | DDL/DML destruction (`DROP`, `DELETE`, `UPDATE`, `COPY`), multi-statement & system-catalog probing | Parses SQL into exact AST; rejects non-`SELECT` nodes, blocks `pg_catalog`, injects `LIMIT` & tenant predicates | `MIT` |
| **[PostgreSQL Row-Level Security (RLS) + Read-Only Roles](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)** | Cross-tenant `JOIN` / `UNION` data exfiltration via prompt injection | Kernel-level DB `CREATE POLICY` bound to `current_setting('app.tenant_id')` + `SET default_transaction_read_only = on` | `PostgreSQL` |
| **[Parameterized Read-Only SQL Templates & Views](https://owasp.org/www-community/attacks/SQL_Injection)** | Unbounded full-table HR/salary dumps & tautology (`OR 1=1`) bypass | Exposes curated SQL views + typed bind parameters rather than raw superuser SQL execution | `Open Pattern` |
| **[Scoped Zero-ETL SQL Locks (KnowledgePipes)](https://ypipe.com/)** | Shadow vector-ETL data copies & un-scoped database dumps | Read-only JDBC connection locks + explicit Store/Context/Asset RBAC scoping | `On-Premise` |

---

## List 5. Deterministic Pre-Execution Airlocks ([Deep-Dive Guide →](deterministic-pre-execution-airlocks/cedar-opa-z3-and-symbolic-airlocks.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[Cedar Policy Language (AWS)](https://github.com/cedar-policy/cedar)** | Unauthorized agent tool calls & privilege escalation (`OWASP LLM06 Excessive Agency`) |  Lean-4-verified `PERMIT`/`FORBID` authorization policies evaluated in microseconds before tool execution | `Apache-2.0` |
| **[Open Policy Agent (OPA / Rego)](https://github.com/open-policy-agent/opa)** | Policy-violating API arguments, egress IPs & Kubernetes/MCP mutations | Datalog-inspired declarative policy engine gating every JSON tool payload | `Apache-2.0` |
| **[Z3 SMT Precondition & Invariant Critics](https://github.com/Z3Prover/z3)** | Financially or clinically unsafe numeric parameters passing JSON syntax checks | Proves mathematical satisfiability (`QF_LIA`/`QF_LRA`) & returns minimal `UNSAT` core on violation | `MIT` |
| **[W3C SHACL + W3C DPV Compliance Shapes](https://www.w3.org/TR/shacl/)** | Missing audit provenance (`PROV-O`) or GDPR Art. 9 sensitive data egress | Closed-world RDF/JSON-LD shape validation before workflow step commit | `W3C` |
| **[AGM Truth Maintenance Memory Sentry](https://github.com/neurosymbolic-ai/symbolic-ai-engines)** | Agent Memory Poisoning & acting on retracted/revoked permissions ('Zombie Context') | Dependency-DAG cascade contraction purging downstream beliefs when permissions or sanctions change | `MIT` |
| **[Kleene K3 Epistemic Abstention Airlock](https://github.com/neurosymbolic-ai/symbolic-ai-engines)** | Guessing unverified parameters under uncertainty | 3-valued (`TRUE`/`FALSE`/`UNKNOWN`) conjunction forcing `ABSTAIN_FETCH_STATE` whenever any precondition is `UNKNOWN` | `MIT` |

---

## Subdirectory Index
- **[`mcp-scanners-and-gateways/mcp-poisoning-scanners-and-gateways.md`](mcp-scanners-and-gateways/mcp-poisoning-scanners-and-gateways.md)** — MCP Security Scanners, Tool-Poisoning Defenses & Local Stdio Isolation
- **[`prompt-injection-and-red-teaming/garak-pyrit-promptfoo-and-scanners.md`](prompt-injection-and-red-teaming/garak-pyrit-promptfoo-and-scanners.md)** — Automated Red-Teaming & Prompt-Injection Scanners (garak, PyRIT, Promptfoo, Giskard, LLM Guard)
- **[`sandboxes-and-isolation/firecracker-gvisor-nsjail-and-wasm.md`](sandboxes-and-isolation/firecracker-gvisor-nsjail-and-wasm.md)** — Zero-Escape Agent Sandboxes (Firecracker MicroVMs, gVisor, Bubblewrap/NsJail, WebAssembly WASI)
- **[`safe-text-to-sql-and-rbac/sql-ast-allowlisting-and-postgres-rls.md`](safe-text-to-sql-and-rbac/sql-ast-allowlisting-and-postgres-rls.md)** — Safe Text-to-SQL, AST Allowlisting & Database Row-Level Security (RLS) Patterns
- **[`deterministic-pre-execution-airlocks/cedar-opa-z3-and-symbolic-airlocks.md`](deterministic-pre-execution-airlocks/cedar-opa-z3-and-symbolic-airlocks.md)** — Deterministic Pre-Execution Airlocks vs. Jailbreakable 'LLM-as-a-Judge' Guardrails (Cedar, OPA, Z3, SHACL)
- **[`examples/mcp_sql_and_tool_airlock_demo.py`](examples/mcp_sql_and_tool_airlock_demo.py)** · **[`data/mcp-and-agent-security-catalog.csv`](data/mcp-and-agent-security-catalog.csv)** · **[`CONTRIBUTING.md`](CONTRIBUTING.md)** · **[`CITATION.cff`](CITATION.cff)** · **[`LICENSE`](LICENSE)**

---

## Selected Security Standards & Threat-Modeling Literature for MCP & AI Agents

- **[OWASP Top 10 for Large Language Model & Agentic AI Applications](https://genai.owasp.org/)** — Industry taxonomy of indirect prompt injection, excessive agency, and insecure plugin/tool design.
- **[Model Context Protocol (MCP) Specification — Security & Trust Boundaries](https://modelcontextprotocol.io/)** — Protocol transport architecture (`stdio` vs. HTTP/SSE), capability negotiation, and host consent rules.
- **[Invariant Labs — Tool Poisoning Attacks & MCP-Scan Research](https://github.com/invariantlabs-ai/mcp-scan)** — Detecting hidden instructions and cross-server exfiltration payloads inside MCP tool descriptions.
- **[Transport & Prompt-Injection Data-Leakage Analysis of Remote MCP Servers](https://www.iunera.com/kraken/machine-learning-ai/the-hidden-data-leakage-risk-of-mcp-servers/)** — Threat analysis of cloud-proxied MCP metadata leakage, schema poisoning, and local `stdio` isolation.
- **[Enterprise MCP, Agentic RBAC & EU AI Act Technical Readiness Matrix](https://www.iunera.com/kraken/machine-learning-ai/ai-agent-mcp-gdpr-eu-ai-act-readiness-scorecard/)** — Audit checklist mapping GDPR, Articles 12/14 logging, and deterministic tool-call policy gates.
- **[Airlocked Local Stdio MCP & SQL-Scoped Runtime Reference (YPipe)](https://ypipe.com/)** — Bundled polyglot MCP process isolation (`Couplings`) and read-only RBAC SQL locks (`KnowledgePipes`).
