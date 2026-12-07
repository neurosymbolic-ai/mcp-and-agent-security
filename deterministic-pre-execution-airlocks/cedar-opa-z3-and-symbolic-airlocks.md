# Deterministic Pre-Execution Airlocks vs. Jailbreakable 'LLM-as-a-Judge' Guardrails (Cedar, OPA, Z3, SHACL)

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`26` Tools & Controls)](../data/mcp-and-agent-security-catalog.csv) · [🛡️ Companion: `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

Defense-in-depth engineering controls for **Model Context Protocol (`MCP`)** servers, database-connected agents, and high-stakes autonomous workflows—prioritizing deterministic pre-execution verification (`0%` jailbreak bypass) over probabilistic prompt warnings.

---

| Tool / Control | Primary Threat Mitigated | Technical Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[Cedar Policy Language (AWS)](https://github.com/cedar-policy/cedar)** | Unauthorized agent tool calls & privilege escalation (`OWASP LLM06 Excessive Agency`) |  Lean-4-verified `PERMIT`/`FORBID` authorization policies evaluated in microseconds before tool execution | `Apache-2.0` |
| **[Open Policy Agent (OPA / Rego)](https://github.com/open-policy-agent/opa)** | Policy-violating API arguments, egress IPs & Kubernetes/MCP mutations | Datalog-inspired declarative policy engine gating every JSON tool payload | `Apache-2.0` |
| **[Z3 SMT Precondition & Invariant Critics](https://github.com/Z3Prover/z3)** | Financially or clinically unsafe numeric parameters passing JSON syntax checks | Proves mathematical satisfiability (`QF_LIA`/`QF_LRA`) & returns minimal `UNSAT` core on violation | `MIT` |
| **[W3C SHACL + W3C DPV Compliance Shapes](https://www.w3.org/TR/shacl/)** | Missing audit provenance (`PROV-O`) or GDPR Art. 9 sensitive data egress | Closed-world RDF/JSON-LD shape validation before workflow step commit | `W3C` |
| **[AGM Truth Maintenance Memory Sentry](https://github.com/neurosymbolic-ai/symbolic-ai-engines)** | Agent Memory Poisoning & acting on retracted/revoked permissions ('Zombie Context') | Dependency-DAG cascade contraction purging downstream beliefs when permissions or sanctions change | `MIT` |
| **[Kleene K3 Epistemic Abstention Airlock](https://github.com/neurosymbolic-ai/symbolic-ai-engines)** | Guessing unverified parameters under uncertainty | 3-valued (`TRUE`/`FALSE`/`UNKNOWN`) conjunction forcing `ABSTAIN_FETCH_STATE` whenever any precondition is `UNKNOWN` | `MIT` |
| **[3-Ring Formal Agent Verification Shield](https://github.com/neurosymbolic-ai/frameworks-and-architectures/blob/main/formal-laws/formal-verification-for-ai-agents.md)** | 'Vibe Operations' split-transaction & multi-hop policy violations | Ring 1 Ontology Entity Resolution + Ring 2 Cumulative State Invariants + Ring 3 Post-Condition Proof (`formal_verification_for_ai_agents.py`) | `MIT` |
