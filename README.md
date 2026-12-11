# MCP & AI Agent Security Directory — Scanners, Sandboxes, Safe Text-to-SQL & Neuro-Symbolic Airlocks [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Connecting autonomous LLM agents and **Model Context Protocol (`MCP`)** servers to corporate SQL databases, shells, and SaaS APIs introduces compound attack surfaces: **MCP tool poisoning, silent 'rug-pull' schema mutations, indirect prompt injection, cross-tenant SQL exfiltration, and `OWASP LLM06` Excessive Agency**.

Because purely neural *'LLM-as-a-Judge'* guardrails operate in the same stochastic token space as the attacker (`>0%` jailbreak bypass), defense-in-depth agent security pairs **empirical red-teaming & schema scanners** with **hardware/OS sandboxes, database-kernel `RLS`, and neuro-symbolic pre-execution airlocks (`Cedar`, `OPA`, `Z3`, `SHACL`, Datalog precondition gates)**.

> 🤖 **Deep AI Research Synthesis — Pull Requests for Corrections & Additions Welcome:**
> This security catalog (`29` tools & architectural controls) was synthesized with **Deep AI Research** and cross-checked against live repositories and research papers. If you spot a repository migration, license change, subtle security caveat, or missing open-source tool, please open a **[Pull Request](https://github.com/neurosymbolic-ai/mcp-and-agent-security/pulls)** or **[Issue](https://github.com/neurosymbolic-ai/mcp-and-agent-security/issues)** (see [`CONTRIBUTING.md`](CONTRIBUTING.md)).

> **🧭 Quick Navigation:**
> - **📊 Full CSV (`29` Tools & Controls):** [`data/mcp-and-agent-security-catalog.csv`](data/mcp-and-agent-security-catalog.csv)
> - **🐍 Runnable MCP & SQL Airlock Demo:** [`examples/mcp_sql_and_tool_airlock_demo.py`](examples/mcp_sql_and_tool_airlock_demo.py) (`python3 examples/mcp_sql_and_tool_airlock_demo.py`)
> - **🔗 Neuro-Symbolic Stack & Companion Repos:** [`neurosymbolic-ai/open-medical-reasoning`](https://github.com/neurosymbolic-ai/open-medical-reasoning) · [`neurosymbolic-ai/symbolizers`](https://github.com/neurosymbolic-ai/symbolizers) · [`neurosymbolic-ai/ontologies-and-schemas`](https://github.com/neurosymbolic-ai/ontologies-and-schemas) · [`neurosymbolic-ai/symbolic-ai-engines`](https://github.com/neurosymbolic-ai/symbolic-ai-engines) · [`neurosymbolic-ai/frameworks-and-architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures) · [`neurosymbolic-ai/reasoning-datasets-and-benchmarks`](https://github.com/neurosymbolic-ai/reasoning-datasets-and-benchmarks) · [`world-ai-observatory/sovereign-and-onprem-ai`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

---

## List 1. MCP Scanners, Gateways & Runtime Isolation ([Deep-Dive Dossier →](mcp-scanners-and-gateways/mcp-poisoning-scanners-and-gateways.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[Snyk Agent Scan (formerly Invariant Labs mcp-scan)](https://github.com/snyk/agent-scan)** | MCP tool poisoning, silent 'rug-pull' tool-description mutations & cross-server shadowing | Static/dynamic inspection + cryptographic hash pinning of MCP server tool schemas and agent skills | `Apache-2.0` |
| **[Cisco AI Defense MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner)** | Malicious MCP tool definitions, data-flow exfiltration & vulnerable Python/MCP dependencies | Multi-engine YARA rules, AST behavioral data-flow inspection & sandboxed package auditing | `Apache-2.0` |
| **[MCPSafetyScanner (arXiv:2504.03767)](https://github.com/johnhalloran321/mcpSafetyScanner)** | Arbitrary code execution, unauthorized remote access & credential theft in MCP servers | Automated multi-agent safety auditing and remediation workflow over local MCP server configs | `MPL-2.0` |
| **[Stacklok ToolHive](https://github.com/stacklok/toolhive)** | Ambient host credential exposure & unisolated local/cluster MCP server execution | Wraps each MCP server in a minimal-privilege container or Kubernetes operator policy boundary | `Apache-2.0` |
| **[Lasso MCP Gateway](https://github.com/lasso-security/mcp-gateway)** | PII/secret leakage & unmonitored MCP tool invocations | Plugin-based MCP interception proxy applying PII redaction, token masking & central audit logging | `MIT` |
| **[Local Stdio Polyglot Isolation & Precondition Gating (e.g., YPipe Couplings)](https://ypipe.com/local-mcp-platform/)** ([`/mcp` Server](https://ypipe.com/mcp/)) | Third-party cloud MCP relay data leakage, host npm/uv drift & unvalidated tool/guideline arguments | Bundled offline Node.js/Python/JBang stdio subprocesses + local Streamable HTTP KnowledgeModule MCP server (`127.0.0.1:12000/mcp`) with neuro-symbolic precondition gating | `Proprietary Preview (Freeware)` |
| **[OWASP GenAI & Agentic Security Guidance](https://genai.owasp.org/)** | OWASP LLM06 Excessive Agency, confused-deputy OAuth passthrough & untrusted remote MCP relays | Per-tool OAuth audience scoping, explicit human approval gates & least-agency capability manifests | `CC-BY-SA-4.0` |

---

## List 2. Red-Teaming & Prompt-Injection Scanners ([Deep-Dive Dossier →](prompt-injection-and-red-teaming/garak-pyrit-promptfoo-and-scanners.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[garak (NVIDIA)](https://github.com/NVIDIA/garak)** | Direct/indirect prompt injection, encoding bypasses, data leakage & jailbreaks | Automated multi-probe LLM vulnerability scanner designed for CI/CD security regression testing | `Apache-2.0` |
| **[PyRIT (Microsoft)](https://github.com/microsoft/PyRIT)** | Multi-turn agentic jailbreaks (Crescendo, TAP) & multimodal indirect prompt injection | Python Risk Identification Tool orchestrating stateful single- and multi-turn red-team campaigns | `MIT` |
| **[Promptfoo Red-Team CI](https://github.com/promptfoo/promptfoo)** | BOLA/BFLA authorization bypass, SQL/shell injection & SSRF in tool-using AI agents | Declarative YAML red-team probes and deterministic assertions integrated into CI pipelines | `MIT` |
| **[Giskard (giskard-oss)](https://github.com/Giskard-AI/giskard-oss)** | RAG hallucination, prompt injection, sycophancy & stereotyping in LLM agents | Open-source Python evaluation & automated vulnerability scan suite for LLM and RAG pipelines | `Apache-2.0` |
| **[Purple Llama (CyberSecEval & LlamaFirewall)](https://github.com/meta-llama/PurpleLlama)** | Insecure code synthesis, cyberattack assistance, interpreter abuse & prompt-injection alignment drift | CyberSecEval benchmark suite + LlamaFirewall / PromptGuard / CodeShield defense components | `MIT Code / Llama Weights` |
| **[LLM Guard (Protect AI — Archived)](https://github.com/protectai/llm-guard)** | Secret/API-key exfiltration, malicious URLs & basic prompt-injection patterns | In-process Python input/output regex and DeBERTa sanitizers (note: repo archived July 2026; pair with active scanners) | `MIT (Archived 2026)` |

---

## List 3. Code & Agent OS Sandboxes ([Deep-Dive Dossier →](sandboxes-and-isolation/firecracker-gvisor-nsjail-and-wasm.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[Firecracker MicroVMs](https://github.com/firecracker-microvm/firecracker)** | Container kernel escape from untrusted agent-generated Python/Bash/C++ code | Rust KVM hardware-virtualized microVMs booting in ~125 ms with a minimal virtual device model | `Apache-2.0` |
| **[gVisor (runsc)](https://github.com/gvisor/gvisor)** | Host Linux kernel syscall exploitation inside Docker/Kubernetes agent pods | User-space application kernel written in Go intercepting and emulating guest syscalls | `Apache-2.0` |
| **[NsJail & Bubblewrap (bwrap)](https://github.com/google/nsjail)** | Filesystem overwrite, /proc snooping & unauthorized outbound network egress in local tool runs | Unprivileged Linux user/mount/net/PID namespaces, cgroups & seccomp-bpf syscall filters | `Apache-2.0 / LGPL-2.0+` |
| **[Wasmtime & Extism (WASI MCP Plugins)](https://github.com/bytecodealliance/wasmtime)** | Arbitrary host filesystem or socket access by third-party MCP tool plugins | Capability-based WebAssembly (WASI) linear-memory sandbox with zero ambient host authority | `Apache-2.0 / BSD-3-Clause` |
| **[E2B Open-Source Sandbox](https://github.com/e2b-dev/E2B)** | Remote code execution (RCE) on host application servers during agent code-interpreter sessions | Firecracker-backed ephemeral VM sandboxes purpose-built for AI code and browser execution | `Apache-2.0` |

---

## List 4. Safe Text-to-SQL & Database RBAC ([Deep-Dive Dossier →](safe-text-to-sql-and-rbac/sql-ast-allowlisting-and-postgres-rls.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[SQLGlot AST Allowlisting & Rewriting](https://github.com/tobymao/sqlglot)** | DDL/DML destruction (DROP, DELETE, UPDATE, COPY), stacked queries & system-catalog probing | Parses SQL into an exact AST; rejects non-SELECT nodes, blocks pg_catalog, and injects LIMIT & tenant predicates | `MIT` |
| **[PostgreSQL Row-Level Security (RLS) + Least-Privilege SELECT Roles](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)** | Cross-tenant JOIN/UNION exfiltration & in-session transaction-mode bypasses | DB-kernel CREATE POLICY + FORCE ROW LEVEL SECURITY bound to current_setting('app.tenant_id') on a NOBYPASSRLS SELECT-only role | `PostgreSQL` |
| **[NVIDIA Auto Ontology (Read-Only Semantic MCP Layer)](https://github.com/NVIDIA/auto-ontology)** | Hallucinated JOIN paths, ambiguous column semantics & unreviewed ad-hoc SQL generation | Profiles DB schemas offline into human-reviewed semantic graphs and exposes governed read-only MCP query tools | `Apache-2.0` |
| **[Parameterized Manifest SQL Templates & Immutable Scope Overrides](https://community.owasp.org/attacks/SQL_Injection)** | Free-form Text-to-SQL tautology (OR 1=1) bypasses & unbounded full-table dumps | Replaces free-form LLM SQL synthesis with fixed operator SQL templates/views, immutable server-side scope overrides & row caps | `Open Pattern` |

---

## List 5. Deterministic Neuro-Symbolic Pre-Execution Airlocks ([Deep-Dive Dossier →](deterministic-pre-execution-airlocks/cedar-opa-z3-and-symbolic-airlocks.md))

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[Cedar Policy Language (AWS)](https://github.com/cedar-policy/cedar)** | Unauthorized agent tool calls & privilege escalation (OWASP LLM06 Excessive Agency) | Lean-4-verified PERMIT/FORBID authorization policies evaluated deterministically in microseconds before tool execution | `Apache-2.0` |
| **[Open Policy Agent (OPA / Rego)](https://github.com/open-policy-agent/opa)** | Policy-violating JSON tool arguments, unauthorized egress domains & cluster mutations | Datalog-inspired declarative Rego policy engine gating every structured tool-call payload | `Apache-2.0` |
| **[Z3 SMT Precondition & Invariant Critics](https://github.com/Z3Prover/z3)** | Financially, physically, or clinically unsafe numeric arguments passing JSON Schema syntax checks | Checks arithmetic/linear invariants (QF_LIA/QF_LRA) before execution and emits minimal UNSAT cores on violation | `MIT` |
| **[W3C SHACL + W3C DPV Compliance Shapes](https://www.w3.org/TR/shacl/)** | Missing audit provenance (PROV-O) or unconsented GDPR Art. 9 sensitive-category data egress | Closed-world W3C SHACL shape validation over symbolized JSON-LD/RDF payloads prior to step commit | `W3C Royalty-Free` |
| **[AGM Truth Maintenance Memory Sentry](https://github.com/neurosymbolic-ai/symbolic-ai-engines)** | Agent memory poisoning & acting on revoked permissions or retracted facts ('Zombie Context') | Justification-DAG cascade contraction purging derived beliefs when upstream permissions or facts are revoked | `Reference Pattern (CC-BY-4.0)` |
| **[Kleene K3 Epistemic Abstention Airlock](https://github.com/neurosymbolic-ai/symbolic-ai-engines)** | Hallucinating or guessing unverified tool parameters under incomplete observability | 3-valued (TRUE/FALSE/UNKNOWN) precondition gate forcing ABSTAIN_FETCH_STATE whenever any required fact is UNKNOWN | `Reference Pattern (CC-BY-4.0)` |
| **[3-Ring Formal Agent Verification Shield](https://github.com/neurosymbolic-ai/frameworks-and-architectures/blob/main/formal-laws/formal-verification-for-ai-agents.md)** | Split-transaction limit bypasses & multi-hop cumulative policy violations | Ring 1 ontology entity resolution + Ring 2 cumulative state invariant check + Ring 3 post-condition verification | `Reference Pattern (CC-BY-4.0)` |

---

## Subdirectory Index
- **[`mcp-scanners-and-gateways/mcp-poisoning-scanners-and-gateways.md`](mcp-scanners-and-gateways/mcp-poisoning-scanners-and-gateways.md)** — MCP Tool-Poisoning Defenses, Rug-Pull Hash Pinning, Container Gateways & Local `stdio` Isolation
- **[`prompt-injection-and-red-teaming/garak-pyrit-promptfoo-and-scanners.md`](prompt-injection-and-red-teaming/garak-pyrit-promptfoo-and-scanners.md)** — Automated Red-Teaming & Prompt-Injection Scanners (`garak`, `microsoft/PyRIT`, `Promptfoo`, `giskard-oss`, `Purple Llama`)
- **[`sandboxes-and-isolation/firecracker-gvisor-nsjail-and-wasm.md`](sandboxes-and-isolation/firecracker-gvisor-nsjail-and-wasm.md)** — Zero-Escape Agent Execution Sandboxes (`Firecracker`, `gVisor`, `NsJail`/`Bubblewrap`, `Wasmtime`/`Extism`, `E2B`)
- **[`safe-text-to-sql-and-rbac/sql-ast-allowlisting-and-postgres-rls.md`](safe-text-to-sql-and-rbac/sql-ast-allowlisting-and-postgres-rls.md)** — Safe Text-to-SQL, `SQLGlot` AST Allowlisting, PostgreSQL `FORCE ROW LEVEL SECURITY` & Manifest Query Scopes
- **[`deterministic-pre-execution-airlocks/cedar-opa-z3-and-symbolic-airlocks.md`](deterministic-pre-execution-airlocks/cedar-opa-z3-and-symbolic-airlocks.md)** — Neuro-Symbolic Pre-Execution Airlocks vs. Jailbreakable 'LLM-as-a-Judge' Guardrails (`Cedar`, `OPA`, `Z3`, `SHACL`, `K3` & `AGM`)
- **[`examples/mcp_sql_and_tool_airlock_demo.py`](examples/mcp_sql_and_tool_airlock_demo.py)** · **[`data/mcp-and-agent-security-catalog.csv`](data/mcp-and-agent-security-catalog.csv)** · **[`CONTRIBUTING.md`](CONTRIBUTING.md)** · **[`CITATION.cff`](CITATION.cff)** · **[`LICENSE`](LICENSE)**

---

## Selected Security Standards, Neuro-Symbolic Verification & Threat-Modeling Literature

- **[OWASP Top 10 for Large Language Model & Agentic AI Applications](https://genai.owasp.org/)** — Industry taxonomy covering prompt injection (LLM01), sensitive information disclosure (LLM02), and excessive agency (LLM06).
- **[Frey, T. (arXiv:2612.11826) — Orthogonal Scaling in Agentic AI: BFCL V4 Safety Guardrails & Symbolic Precondition Verification](https://arxiv.org/abs/2612.11826)** — Demonstrates how deterministic symbolic precondition checks prevent invalid tool invocations (Live Irrelevance) even with a `0.8B` local CPU model.
- **[Model Context Protocol (MCP) Specification — Security & Trust Boundaries](https://modelcontextprotocol.io/)** — Protocol transport architecture (local stdio vs. remote HTTP/SSE), capability negotiation, and host user-consent requirements.
- **[Radosevich, B. & Halloran, J. (arXiv:2504.03767) — MCP Safety Audit: LLMs with the Model Context Protocol Allow Major Security Exploits](https://arxiv.org/abs/2504.03767)** — Empirical exploit evaluation of MCP servers introducing automated multi-agent auditing (MCPSafetyScanner).
- **[Kambhampati, S. et al. (ICML 2024, arXiv:2402.01817) — LLM-Modulo Frameworks for Verifiable Planning](https://arxiv.org/abs/2402.01817)** — Formal generate-test-critique architecture decoupling untrusted neural proposals from sound deterministic verifiers.
- **[What Is Neuro-Symbolic AI? Deterministic Symbolic Critics vs. Probabilistic Guardrails](https://www.iunera.com/kraken/neuro-symbolic-ai/what-is-neuro-symbolic-ai/)** — Architectural overview of how bidirectional neuro-symbolic loops enforce hard logic and policy invariants over stochastic LLMs.
- **[Henry Kautz's Six Neuro-Symbolic Architectures & Solver-Gated Agent Harnesses](https://www.iunera.com/kraken/neuro-symbolic-ai/six-types-of-neuro-symbolic-ai-kautz-taxonomy-and-alphageometry/)** — Mapping Kautz Type 3 and Type 6 neural-symbolic couplings onto verifiable tool-calling and theorem/SMT critics.
- **[Transport & Prompt-Injection Data-Leakage Analysis of Remote MCP Servers](https://www.iunera.com/kraken/machine-learning-ai/the-hidden-data-leakage-risk-of-mcp-servers/)** — Threat analysis of third-party cloud MCP relays, silent schema poisoning, and local stdio process isolation.
- **[Enterprise MCP, Agentic RBAC & EU AI Act Technical Readiness Matrix](https://www.iunera.com/kraken/machine-learning-ai/ai-agent-mcp-gdpr-eu-ai-act-readiness-scorecard/)** — Engineering audit checklist mapping GDPR data minimization, EU AI Act Articles 12/14 logging, and pre-execution tool gates.
- **[Local-First Neuro-Symbolic & Stdio MCP Runtime Reference (YPipe)](https://ypipe.com/)** — Reference JVM + native runtime combining [bundled offline stdio MCP couplings (`ypipe.com/local-mcp-platform`)](https://ypipe.com/local-mcp-platform/), [stateless Streamable HTTP KnowledgeModule MCP (`ypipe.com/mcp`)](https://ypipe.com/mcp/), fixed manifest SQL scopes, and neuro-symbolic precondition guards.
