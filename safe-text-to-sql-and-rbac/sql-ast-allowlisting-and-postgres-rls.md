# Safe Text-to-SQL, AST Allowlisting & Database Row-Level Security (RLS) Patterns

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`26` Tools & Controls)](../data/mcp-and-agent-security-catalog.csv) · [🛡️ Companion: `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

Defense-in-depth engineering controls for **Model Context Protocol (`MCP`)** servers, database-connected agents, and high-stakes autonomous workflows—prioritizing deterministic pre-execution verification (`0%` jailbreak bypass) over probabilistic prompt warnings.

---

| Tool / Control | Primary Threat Mitigated | Technical Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[SQLGlot AST Allowlisting & Rewriting](https://github.com/tobymao/sqlglot)** | DDL/DML destruction (`DROP`, `DELETE`, `UPDATE`, `COPY`), multi-statement & system-catalog probing | Parses SQL into exact AST; rejects non-`SELECT` nodes, blocks `pg_catalog`, injects `LIMIT` & tenant predicates | `MIT` |
| **[PostgreSQL Row-Level Security (RLS) + Read-Only Roles](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)** | Cross-tenant `JOIN` / `UNION` data exfiltration via prompt injection | Kernel-level DB `CREATE POLICY` bound to `current_setting('app.tenant_id')` + `SET default_transaction_read_only = on` | `PostgreSQL` |
| **[NVIDIA Auto Ontology (Read-Only Semantic MCP Layer)](https://github.com/NVIDIA/auto-ontology)** | Hallucinated `JOIN` paths, ambiguous column semantics & uncertified SQL queries | Crawls & profiles DB catalogs offline, stages human-certified ontologies ([`ontologies-and-schemas`](https://github.com/neurosymbolic-ai/ontologies-and-schemas)), and serves read-only MCP tools | `Apache-2.0` |
| **[Parameterized Read-Only SQL Templates & Views](https://owasp.org/www-community/attacks/SQL_Injection)** | Unbounded full-table HR/salary dumps & tautology (`OR 1=1`) bypass | Exposes curated SQL views + typed bind parameters rather than raw superuser SQL execution | `Open Pattern` |
| **[Scoped Zero-ETL SQL Locks (KnowledgePipes)](https://ypipe.com/)** | Shadow vector-ETL data copies & un-scoped database dumps | Read-only JDBC connection locks + explicit Store/Context/Asset RBAC scoping | `On-Premise` |
