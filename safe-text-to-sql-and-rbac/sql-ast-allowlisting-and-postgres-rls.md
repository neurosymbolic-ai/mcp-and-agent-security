# Safe Text-to-SQL, `SQLGlot` AST Allowlisting, PostgreSQL `RLS` & Manifest Query Scopes

[← `MCP & AI Agent Security` Master List](../README.md) · [📊 Security Catalog CSV (`29` Controls)](../data/mcp-and-agent-security-catalog.csv) · [🧠 `Frameworks & Architectures`](https://github.com/neurosymbolic-ai/frameworks-and-architectures) · [🛡️ `Sovereign & On-Premise AI`](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)

Granting an LLM agent direct `Text-to-SQL` execution over a multi-tenant database is one of the highest-risk agentic patterns: an indirect prompt injection hidden in a customer ticket can coerce the model into emitting stacked DDL (`; DROP TABLE`), `UNION SELECT` credential dumps from `pg_catalog`, or tautology predicates (`OR 1=1`) that leak every tenant's rows.

---

## 1. Verified Safe Text-to-SQL & Database Access Controls

| Tool / Security Control | Threat Mitigated | Mechanism | License |
| :--- | :--- | :--- | :---: |
| **[SQLGlot AST Allowlisting & Rewriting](https://github.com/tobymao/sqlglot)** | DDL/DML destruction (DROP, DELETE, UPDATE, COPY), stacked queries & system-catalog probing | Parses SQL into an exact AST; rejects non-SELECT nodes, blocks pg_catalog, and injects LIMIT & tenant predicates | `MIT` |
| **[PostgreSQL Row-Level Security (RLS) + Least-Privilege SELECT Roles](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)** | Cross-tenant JOIN/UNION exfiltration & in-session transaction-mode bypasses | DB-kernel CREATE POLICY + FORCE ROW LEVEL SECURITY bound to current_setting('app.tenant_id') on a NOBYPASSRLS SELECT-only role | `PostgreSQL` |
| **[NVIDIA Auto Ontology (Read-Only Semantic MCP Layer)](https://github.com/NVIDIA/auto-ontology)** | Hallucinated JOIN paths, ambiguous column semantics & unreviewed ad-hoc SQL generation | Profiles DB schemas offline into human-reviewed semantic graphs and exposes governed read-only MCP query tools | `Apache-2.0` |
| **[Parameterized Manifest SQL Templates & Immutable Scope Overrides](https://community.owasp.org/attacks/SQL_Injection)** | Free-form Text-to-SQL tautology (OR 1=1) bypasses & unbounded full-table dumps | Replaces free-form LLM SQL synthesis with fixed operator SQL templates/views, immutable server-side scope overrides & row caps | `Open Pattern` |

---

## 2. Critical PostgreSQL Hardening Pattern (Avoiding the `transaction_read_only` Trap)

> **Security Warning:** Do **not** rely solely on `SET default_transaction_read_only = on;` when executing LLM-generated SQL! If an attacker achieves arbitrary SQL statement execution on that session, they can execute `SET default_transaction_read_only = off;` unless write privileges are revoked at the database-role level. Furthermore, table owners bypass PostgreSQL `RLS` unless `FORCE ROW LEVEL SECURITY` is enabled.

```sql
-- 1. Create a dedicated non-superuser, non-owner role with NOBYPASSRLS and SELECT-only grants
CREATE ROLE agent_readonly NOLOGIN NOBYPASSRLS;
GRANT USAGE ON SCHEMA app TO agent_readonly;
GRANT SELECT (invoice_id, tenant_id, status, total_eur) ON app.invoices TO agent_readonly;
REVOKE ALL ON SCHEMA pg_catalog, information_schema FROM agent_readonly;

-- 2. Enforce kernel-level Row-Level Security (even for table owners via FORCE)
ALTER TABLE app.invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.invoices FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON app.invoices
    FOR SELECT
    TO agent_readonly
    USING (tenant_id = current_setting('app.tenant_id', true));
```

At query time, the host application—**never the LLM**—binds the authenticated user's tenant context inside a local transaction (`SELECT set_config('app.tenant_id', $1, true);`) after validating the SQL AST via `SQLGlot` (see [`examples/mcp_sql_and_tool_airlock_demo.py`](../examples/mcp_sql_and_tool_airlock_demo.py)).

---

## 3. Eliminating Free-Form LLM SQL via Ontology & Manifest Templates

For regulated production workflows, the safest `Text-to-SQL` query is one the LLM never writes directly:
- **Certified Ontology-to-Query Layers (`NVIDIA Auto Ontology`):** Profile relational catalogs offline, require human review of join paths and column semantics (see [`ontologies-and-schemas`](https://github.com/neurosymbolic-ai/ontologies-and-schemas)), and expose typed read-only MCP query tools.
- **Declarative Manifest SQL Templates & Immutable Scope Overrides:** Platforms such as [YPipe `KnowledgePipes`](https://www.iunera.com/kraken/machine-learning-ai/ypipe-knowledgepipes-declarative-local-on-premise-rag-vector-sql/) bind retrieval to operator-authored SQL templates (`retrievalQueryTemplate`), deterministically overwrite any caller-supplied filter keys with immutable server-side `scopeParameters`, cap returned rows (`topK`), and connect using `SELECT`-only database credentials.
