# Automated Red-Teaming & Prompt-Injection Scanners (garak, PyRIT, Promptfoo, Giskard, LLM Guard)

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`26` Tools & Controls)](../data/mcp-and-agent-security-catalog.csv) · [🛡️ Companion: `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

Defense-in-depth engineering controls for **Model Context Protocol (`MCP`)** servers, database-connected agents, and high-stakes autonomous workflows—prioritizing deterministic pre-execution verification (`0%` jailbreak bypass) over probabilistic prompt warnings.

---

| Tool / Control | Primary Threat Mitigated | Technical Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[garak (NVIDIA)](https://github.com/NVIDIA/garak)** | Direct/indirect prompt injection, encoding bypasses, data leakage & jailbreaks | Automated multi-probe LLM vulnerability scanner for CI/CD pipelines | `Apache-2.0` |
| **[PyRIT (Microsoft)](https://github.com/Azure/PyRIT)** | Multi-turn agentic jailbreaks & multimodal indirect prompt injection | Python Risk Identification Toolkit orchestrating automated red-team campaigns | `MIT` |
| **[Promptfoo Red-Team CI](https://github.com/promptfoo/promptfoo)** | BOLA/BFLA authorization bypass, SQL/shell injection & SSRF in AI agents | Declarative YAML red-team assertions integrated into GitHub Actions | `MIT` |
| **[Giskard](https://github.com/Giskard-AI/giskard)** | RAG hallucination, sycophancy, stereotyping & prompt injection | Local Python test suite & EU AI Act compliance report generator | `Apache-2.0` |
| **[Purple Llama CyberSecEval](https://github.com/meta-llama/PurpleLlama)** | Insecure code generation, cyberattack assistance & interpreter abuse | Benchmark + LlamaFirewall / PromptGuard classifier baselines | `MIT / Open` |
| **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** | Secret/API-key exfiltration, malicious URLs & prompt injection | In-process input/output sanitizers & regex/DeBERTa scanners | `MIT` |
