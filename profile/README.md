# Kaizen AI Systems

Open-source SDKs, CLI, MCP server, and copy-paste starter apps for **Kaizen AI Systems** (MIT License):

- **Kai:** Let customers or AI assistants ask questions about a PostgreSQL or MySQL database in plain English — with strict per-tenant row isolation and zero made-up answers.
- **Enzan:** Compare live cloud GPU prices (H100/A100) and audit your LLM spend and routing savings.
- **Sōzō:** Generate realistic, repeatable synthetic CSV test data for CI and staging.

🌐 **[Website](https://www.kaizenaisystems.com)** · 📖 **[Quickstart Guide](https://www.kaizenaisystems.com/guide)** · 🔒 **[Tenant Isolation & Security](https://www.kaizenaisystems.com/security#tenant-isolation)** · 📋 **[API Docs](https://www.kaizenaisystems.com/docs)**

---

## Official SDKs, CLI & MCP Server

| Repo | What it does | Install |
| --- | --- | --- |
| [**sdk-typescript**](https://github.com/kaizen-ai-systems/sdk-typescript) | Official TypeScript / Node.js client for Kai, Enzan, and Sōzō | `npm install @kaizen-ai-systems/sdk` |
| [**sdk-python**](https://github.com/kaizen-ai-systems/sdk-python) | Official Python client (sync + async) for Kai, Enzan, and Sōzō | `pip install kaizen-ai-sdk` |
| [**sdk-go**](https://github.com/kaizen-ai-systems/sdk-go) | Official Go client for Kai, Enzan, and Sōzō | `go get github.com/kaizen-ai-systems/sdk-go@latest` |
| [**kai-cli**](https://github.com/kaizen-ai-systems/kai-cli) | Official Go CLI (`kai`) to query databases, manage confirmed meanings, tenant policies, and tenant tokens from your terminal or CI | `go install github.com/kaizen-ai-systems/kai-cli/cmd/kai@latest` |
| [**mcp-server**](https://github.com/kaizen-ai-systems/mcp-server) | Connect Claude Desktop or Cursor directly to Kaizen (supports tenant-only Postgres mode) | `go install github.com/kaizen-ai-systems/mcp-server@latest` |

---

## Starter Apps & Code Examples (MIT)

Every repo below is a small, self-contained project with comments for beginners and an offline test suite you can run right away — no database required to test.

### Embed "Ask Your Data" in Multi-Tenant SaaS Apps (PostgreSQL)

| Repo | Language | What it does |
| --- | --- | --- |
| [**kai-embedded-nextjs-starter**](https://github.com/kaizen-ai-systems/kai-embedded-nextjs-starter) | Next.js · TypeScript | Full Next.js web app with an "Ask Kai" box. Mints a per-customer token on the server, enforces Postgres Row-Level Security + SQL proof, and includes a prompt-injection break-test. |
| [**kai-embedded-fastapi-starter**](https://github.com/kaizen-ai-systems/kai-embedded-fastapi-starter) | FastAPI · Python | Python FastAPI API + simple web UI for multi-tenant "Ask Kai". Enforces Postgres Row-Level Security + SQL proof, hides internal metadata, and includes full `pytest` tests. |
| [**kai-tenant-mcp-starter**](https://github.com/kaizen-ai-systems/kai-tenant-mcp-starter) | MCP · Bash · Python | Drop-in Claude Desktop and Cursor configs + a helper script that locks an AI assistant to one customer's Postgres rows only. |

### Natural-Language SQL, Business Meanings & Alerts

| Repo | Language | What it does |
| --- | --- | --- |
| [**kai-orders-quickstart-ts**](https://github.com/kaizen-ai-systems/kai-orders-quickstart-ts) | TypeScript | Try text-to-SQL in 60 seconds with zero database setup. Spins up a sample orders database, asks a question, handles follow-up clarifications, and prints the SQL and rows. |
| [**kai-confirmed-meanings-ts**](https://github.com/kaizen-ai-systems/kai-confirmed-meanings-ts) | TypeScript | Teach Kai what cryptic numbers in your database mean (like `status = 2` means `"Paid"`), preview the mapping before saving, and check that future queries use it. |
| [**kai-unanswered-glossary-py**](https://github.com/kaizen-ai-systems/kai-unanswered-glossary-py) | Python | See which questions Kai could not answer over the last 7 days (without exposing any customer's prompt) and add clear glossary labels for confusing column names. |
| [**kai-verified-alerts-go**](https://github.com/kaizen-ai-systems/kai-verified-alerts-go) | Go | Save and approve a SQL report once, run it repeatedly with zero AI/LLM calls at runtime, and attach a scheduled threshold alert (dry-run + auto-paused). |

### GPU Pricing, LLM Spend Audits & Synthetic Test Data

| Repo | Language | What it does |
| --- | --- | --- |
| [**enzan-gpu-deal-finder-py**](https://github.com/kaizen-ai-systems/enzan-gpu-deal-finder-py) | Python | Find live, training-ready H100 and A100 cloud GPU deals under $4/hour ranked by interconnect speed and price. Needs an API key only. |
| [**enzan-llm-routing-audit-ts**](https://github.com/kaizen-ai-systems/enzan-llm-routing-audit-ts) | TypeScript | Read-only CLI that prints your 7-day LLM spend by model, your current routing setup, and estimated 30-day routing savings. Needs an API key only. |
| [**sozo-deterministic-fixtures-go**](https://github.com/kaizen-ai-systems/sozo-deterministic-fixtures-go) | Go | Generate realistic fake customer CSV files with a fixed seed and verify two runs match byte-for-byte for repeatable CI tests. Needs an API key only. |
