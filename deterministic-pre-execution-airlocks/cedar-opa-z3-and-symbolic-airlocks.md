# Deterministic Neuro-Symbolic Pre-Execution Airlocks vs. Jailbreakable 'LLM-as-a-Judge' Guardrails

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`29` Controls)](../data/mcp-and-agent-security-catalog.csv) · [🧠 `Frameworks & Architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures) · [🛡️ `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

A recurring anti-pattern in agentic AI is using a second LLM prompt (*"You are a security reviewer; check whether this tool call is safe"*) to gate a primary LLM's tool calls. Because both models share the same fragile autoregressive failure modes—and cannot reliably compute multi-step arithmetic, transitive graph reachability, or revoked temporal permissions—**probabilistic LLM judges fail precisely on adversarial inputs**.

In **Neuro-Symbolic AI** (`Kautz Type 3` / Kambhampati's **LLM-Modulo** architecture; see [What Is Neuro-Symbolic AI?](https://www.iunera.com/kraken/neuro-symbolic-ai/what-is-neuro-symbolic-ai/)), the LLM is treated strictly as an **untrusted candidate proposer**, while a **deterministic symbolic airlock** holds sole authority to approve, abstain, or return a formal counterexample before any side-effecting tool executes.

---

## 1. Verified Policy Engines, Solvers & Neuro-Symbolic Airlock Patterns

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

## 2. Layered Neuro-Symbolic Pre-Execution Pipeline

```text
Untrusted LLM Tool Proposal:  transfer_funds(payee="Vendor_X", amount=4800)
          │
          ▼
[Gate 1: Authorization Policy]  Cedar / OPA Rego  ──► Is caller permitted to invoke `transfer_funds`?
          │
          ▼
[Gate 2: Epistemic & Belief Check]  Kleene K3 + AGM TMS + Datalog Preconditions
          │   ──► Are all required state facts verified TRUE (none UNKNOWN or retracted)?
          ▼
[Gate 3: Ontological & Arithmetic Invariants]  SHACL + Z3 SMT (`QF_LRA`)
          │   ──► Does `daily_spent + 4800 <= tenant_cap` and does `Vendor_X` satisfy approved ontology shape?
          ▼
   PASS (0 Violations) ──► Execute Isolated MCP Tool & Append W3C PROV-O Audit Record
   FAIL / UNKNOWN      ──► Block Execution (`0` side effects) & Return Structured Violation / UNSAT Core
```

---

## 3. Executable Reference Implementations Across the `neurosymbolic-ai` Stack

- **Local MCP Hash-Pinning + Read-Only SQL Gate:** [`examples/mcp_sql_and_tool_airlock_demo.py`](../examples/mcp_sql_and_tool_airlock_demo.py) (in this repository).
- **3-Ring Cumulative Invariant Shield & `Kleene K3` / `LLM-Modulo` Loops:** [`formal_verification_for_ai_agents.py`](https://github.com/neurosymbolic-ai/frameworks-and-architectures/blob/main/examples/formal_verification_for_ai_agents.py) and [`run_neurosymbolic_architecture_primitives.py`](https://github.com/neurosymbolic-ai/frameworks-and-architectures/blob/main/examples/run_neurosymbolic_architecture_primitives.py) in [`neurosymbolic-ai/frameworks-and-architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures).
- **Standalone `Z3`, `Clingo`, `Datalog`, `SHACL`, `Drools` & `AGM` Engines:** [`neurosymbolic-ai/symbolic-ai-engines`](https://github.com/neurosymbolic-ai/symbolic-ai-engines).
