# Kaizen AI Systems

[kaizenaisystems.com](https://www.kaizenaisystems.com/?utm_source=github&utm_medium=referral&utm_campaign=kai) · [Guide](https://www.kaizenaisystems.com/guide?utm_source=github&utm_medium=referral&utm_campaign=guide) · [Run behind your VPC](https://www.kaizenaisystems.com/guide?utm_source=github&utm_medium=referral&utm_campaign=guide#vpc) · [Security](https://www.kaizenaisystems.com/security?utm_source=github&utm_medium=referral&utm_campaign=kai#tenant-isolation) · [API Reference](https://www.kaizenaisystems.com/docs?utm_source=github&utm_medium=referral&utm_campaign=sdk)

Kaizen makes three developer tools: Kai, Enzan, and Sōzō. The SDKs, CLI, MCP server, and starter projects here are open source under the MIT License.

Kai turns plain-English questions into read-only SQL for PostgreSQL, MySQL, and MariaDB, with per-customer tenant scoping. It shows the SQL behind every answer and checks that each query is a single read-only `SELECT` that stays within one tenant when scoped. When Kai cannot support an answer, it declines.

Enzan tracks AI model costs, estimates model-routing savings, and compares live cloud GPU prices for H100, A100, and other GPUs.

Sōzō generates schema-aware synthetic CSV test data from a seed.

## Two ways to run Kai

| Setup | How it works |
| --- | --- |
| Behind your VPC | Export your schema with `kai schema export`, then run queries from your own backend with `executeVerified` (TypeScript), `execute_verified` (Python), or `ExecuteVerified` (Go). Works with PostgreSQL, MySQL, and MariaDB. Database credentials and result rows stay on your network. |
| Connected database | Connect a read-only PostgreSQL or MySQL database and Kai runs each query in a read-only transaction. You can also confirm what coded columns mean, such as `status = 2`. |

## SDKs, CLI, and MCP server

| Repo | What it does | Install |
| --- | --- | --- |
| [sdk-typescript](https://github.com/kaizen-ai-systems/sdk-typescript) | TypeScript and Node.js client for Kai, Enzan, and Sōzō | `npm install @kaizen-ai-systems/sdk` |
| [sdk-python](https://github.com/kaizen-ai-systems/sdk-python) | Python client for Kai, Enzan, and Sōzō, with sync and async support | `pip install kaizen-ai-sdk` |
| [sdk-go](https://github.com/kaizen-ai-systems/sdk-go) | Go client for Kai, Enzan, and Sōzō | `go get github.com/kaizen-ai-systems/sdk-go@latest` |
| [kai-cli](https://github.com/kaizen-ai-systems/kai-cli) | Query databases, export schemas, and manage confirmed meanings, tenant policies, and tenant tokens from your terminal or CI | `go install github.com/kaizen-ai-systems/kai-cli/cmd/kai@latest` |
| [mcp-server](https://github.com/kaizen-ai-systems/mcp-server) | Connect Claude Desktop or Cursor to Kaizen, with an optional tenant-only PostgreSQL mode | `go install github.com/kaizen-ai-systems/mcp-server@latest` |

## Starter projects

Each repo below is a well-commented, self-contained project with offline tests you can run without a database or API key.

### Add Kai to a multi-tenant app

These three starters run against a PostgreSQL database. Kai parses each query and checks that it stays within one tenant, and PostgreSQL Row-Level Security (`FORCE ROW LEVEL SECURITY`) enforces the same limit in the database.

| Repo | Built with | What it does |
| --- | --- | --- |
| [kai-embedded-nextjs-starter](https://github.com/kaizen-ai-systems/kai-embedded-nextjs-starter) | Next.js, TypeScript | A web app with an "Ask Kai" box. It creates a per-customer token on the server and includes a prompt-injection test that tries to break tenant isolation. |
| [kai-embedded-fastapi-starter](https://github.com/kaizen-ai-systems/kai-embedded-fastapi-starter) | FastAPI, Python | An API and simple web page for "Ask Kai". It keeps internal metadata out of responses and includes end-to-end `pytest` tests. |
| [kai-tenant-mcp-starter](https://github.com/kaizen-ai-systems/kai-tenant-mcp-starter) | MCP, Bash, Python | Claude Desktop and Cursor configs, plus a launcher script that limits an AI assistant to one customer's rows. |

### Try Kai

| Repo | Built with | What it does |
| --- | --- | --- |
| [kai-orders-quickstart-ts](https://github.com/kaizen-ai-systems/kai-orders-quickstart-ts) | TypeScript | Ask questions about a sample orders database, answer follow-up clarifications, and see the SQL and rows. No database setup needed. |
| [kai-confirmed-meanings-ts](https://github.com/kaizen-ai-systems/kai-confirmed-meanings-ts) | TypeScript | Teach Kai that `status = 2` means Paid. Preview the mapping before you save it, then check that new queries use it. |
| [kai-unanswered-glossary-py](https://github.com/kaizen-ai-systems/kai-unanswered-glossary-py) | Python | Count the questions Kai could not answer over the last 7 days, without exposing customer prompts. Then add clear labels for confusing column names. |
| [kai-verified-alerts-go](https://github.com/kaizen-ai-systems/kai-verified-alerts-go) | Go | Save and approve a SQL report once, then rerun it with no AI model calls. Attach a scheduled threshold alert, which the example tests with a dry run and leaves paused. |

### Try Enzan and Sōzō

Running these against the live service takes only a Kaizen API key.

| Repo | Built with | What it does |
| --- | --- | --- |
| [enzan-gpu-deal-finder-py](https://github.com/kaizen-ai-systems/enzan-gpu-deal-finder-py) | Python | Find live H100 and A100 cloud offers suited to training for under $4 an hour, ranked by interconnect speed and price. |
| [enzan-llm-routing-audit-ts](https://github.com/kaizen-ai-systems/enzan-llm-routing-audit-ts) | TypeScript | A read-only CLI that prints 7 days of spend by AI model, your current routing setup, and estimated 30-day routing savings. |
| [sozo-deterministic-fixtures-go](https://github.com/kaizen-ai-systems/sozo-deterministic-fixtures-go) | Go | Generate synthetic customer CSV files from a fixed seed and check that two runs produce matching records for CI tests. |
