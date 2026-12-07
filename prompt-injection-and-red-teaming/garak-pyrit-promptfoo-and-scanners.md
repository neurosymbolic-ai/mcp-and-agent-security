# Automated Red-Teaming & Prompt-Injection Scanners (`garak`, `PyRIT`, `Promptfoo`, `Giskard`, `Purple Llama`)

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`29` Controls)](../data/mcp-and-agent-security-catalog.csv) · [🧠 `Frameworks & Architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures) · [🛡️ `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

Empirical red-teaming and prompt-injection scanners act as **CI/CD regression fuzzers** for AI applications: they probe direct jailbreaks, indirect RAG/document injections, encoding obfuscations (Base64, Unicode homoglyphs, Braille), and BOLA/SSRF tool abuse before deployment.

---

## 1. Verified Open-Source Red-Teaming & Vulnerability Suites

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[garak (NVIDIA)](https://github.com/NVIDIA/garak)** | Direct/indirect prompt injection, encoding bypasses, data leakage & jailbreaks | Automated multi-probe LLM vulnerability scanner designed for CI/CD security regression testing | `Apache-2.0` |
| **[PyRIT (Microsoft)](https://github.com/microsoft/PyRIT)** | Multi-turn agentic jailbreaks (Crescendo, TAP) & multimodal indirect prompt injection | Python Risk Identification Tool orchestrating stateful single- and multi-turn red-team campaigns | `MIT` |
| **[Promptfoo Red-Team CI](https://github.com/promptfoo/promptfoo)** | BOLA/BFLA authorization bypass, SQL/shell injection & SSRF in tool-using AI agents | Declarative YAML red-team probes and deterministic assertions integrated into CI pipelines | `MIT` |
| **[Giskard (giskard-oss)](https://github.com/Giskard-AI/giskard-oss)** | RAG hallucination, prompt injection, sycophancy & stereotyping in LLM agents | Open-source Python evaluation & automated vulnerability scan suite for LLM and RAG pipelines | `Apache-2.0` |
| **[Purple Llama (CyberSecEval & LlamaFirewall)](https://github.com/meta-llama/PurpleLlama)** | Insecure code synthesis, cyberattack assistance, interpreter abuse & prompt-injection alignment drift | CyberSecEval benchmark suite + LlamaFirewall / PromptGuard / CodeShield defense components | `MIT Code / Llama Weights` |
| **[LLM Guard (Protect AI — Archived)](https://github.com/protectai/llm-guard)** | Secret/API-key exfiltration, malicious URLs & basic prompt-injection patterns | In-process Python input/output regex and DeBERTa sanitizers (note: repo archived July 2026; pair with active scanners) | `MIT (Archived 2026)` |

---

## 2. Critical Engineering Caveats (2026)

1. **Repository & Maintenance Hygiene:**
   - **Microsoft `PyRIT`** actively develops at [`microsoft/PyRIT`](https://github.com/microsoft/PyRIT) (`MIT`); the older `Azure/PyRIT` stub is archived.
   - **Giskard's** open-source Python scan library lives at [`Giskard-AI/giskard-oss`](https://github.com/Giskard-AI/giskard-oss) (`Apache-2.0`).
   - **Protect AI's `llm-guard`** ([`protectai/llm-guard`](https://github.com/protectai/llm-guard)) was **archived in July 2026** following Palo Alto Networks' acquisition of Protect AI; its static Hugging Face classifier weights no longer receive updates against newer injection techniques, so treat it only as a legacy reference rather than a sole runtime defense.
2. **Why Neural Classifiers Alone Cannot Guarantee `0%` Bypass:**
   - Classifier guardrails (`PromptGuard`, DeBERTa injection detectors, or *'LLM-as-a-Judge'* prompts) remain differentiable/statistical models susceptible to adaptive adversarial suffixes and multi-turn crescendo attacks.
   - Use red-team suites (`garak`, `microsoft/PyRIT`, `Promptfoo`) to measure attack surface reduction in CI, while enforcing hard safety invariants in **non-neural symbolic airlocks** ([`deterministic-pre-execution-airlocks`](../deterministic-pre-execution-airlocks/cedar-opa-z3-and-symbolic-airlocks.md)) where prompt phrasing has zero influence on policy evaluation.
