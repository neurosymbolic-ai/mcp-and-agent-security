# Contributing to `neurosymbolic-ai/mcp-and-agent-security`

> 🤖 **Deep AI Research Synthesis — Community Reviews & Pull Requests Welcome!**
> This directory, its security comparison matrix, and its architectural guides were synthesized using **Deep AI Research** against primary repositories, CVEs/papers, and standards documentation. Because open-source security tools evolve rapidly (repository transfers, license updates, archived packages, and new exploit classes), **Pull Requests for factual corrections, updated advisories, and new security controls are warmly welcomed!**

## How to Submit a Correction or New Security Control

1. **Verify Live Repository & SPDX License:** Confirm the primary GitHub/project URL returns HTTP `200`, check whether the repository is actively maintained or archived, and record the exact `LICENSE` (`Apache-2.0`, `MIT`, `MPL-2.0`, `LGPL-2.0+`, etc.).
2. **Distinguish Deterministic Controls vs. Heuristic Filters:** Clearly state whether a tool provides **deterministic enforcement** (e.g., KVM hardware virtualization, DB-kernel `FORCE ROW LEVEL SECURITY`, `Cedar`/`OPA`/`Z3` formal policy evaluation) or **probabilistic/heuristic detection** (e.g., DeBERTa/LLM classifiers or red-team fuzzing).
3. **Update Synchronized Files:** Add or update the entry in:
   - [`README.md`](README.md)
   - [`data/mcp-and-agent-security-catalog.csv`](data/mcp-and-agent-security-catalog.csv)
   - The corresponding technical dossier under `mcp-scanners-and-gateways/`, `prompt-injection-and-red-teaming/`, `sandboxes-and-isolation/`, `safe-text-to-sql-and-rbac/`, or `deterministic-pre-execution-airlocks/`.
