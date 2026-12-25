# Chatbooks

**Bookkeeping that is easy to use and built so the numbers can't quietly go wrong.**

Chatbooks is an accounting app for project-based businesses. People work with familiar ideas such as Money, Activity, Projects and Reports. Underneath, a strict double-entry engine guards every change to the books.

## Highlights

| | |
|---|---|
| **Always balanced** | Every posted entry must balance, and amounts are whole minor units, never floating-point numbers. |
| **Nothing posts by accident** | Each change starts as a proposal that is checked and then confirmed by a signed-in person. |
| **History can't be rewritten** | Posted entries can't be edited or deleted. Mistakes are fixed with a reversal that stays on record. |
| **Real reports** | Trial balance, income statement, balance sheet, cash flow and general ledger, all derived from the ledger. |
| **Separated by design** | Each organization's data is isolated, with role-based permissions and an append-only audit log. |

## How a transaction is posted

```mermaid
flowchart LR
    A[Proposal] --> B[Validation] --> C[Confirmation by a person] --> D[Atomic posting] --> E[(Ledger and audit log)]
```

The browser never writes to the ledger. It talks to a Next.js proxy, which calls the FastAPI service, and only the accounting engine can post.

## Quick start

You need Python 3.12+, [uv](https://docs.astral.sh/uv/) and Node.js.

**Backend**, at http://127.0.0.1:8000 with API docs at `/docs`:

```bash
uv sync --locked --extra dev
uv run chatbook-api
```

**Frontend**, in a second terminal:

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

There is also a command-line interface: `uv run chatbook --help`.

<details>
<summary>Backend settings</summary>

| Variable | What it sets |
|---|---|
| `CHATBOOK_DB_PATH` | The SQLite database file |
| `CHATBOOK_HOST` | The address the API listens on |
| `CHATBOOK_PORT` | The port the API listens on |

SQLite supports one writer here, so run a single backend process.

</details>

## Project layout

| Path | What it does |
|---|---|
| `chatbook/` | FastAPI service, accounting engine, storage and CLI |
| `frontend/` | Next.js customer app |
| `tests/` | Accounting, API, migration, concurrency and deployment tests |
| `docs/` | Product, accounting, security and design documentation |

## Checks

```bash
uv run --locked --extra dev python -m unittest discover -v
uv run --locked --extra dev mypy
uv run --locked --extra dev ruff check .
```

In `frontend/`, run `npm test`, `npm run typecheck` and `npm run lint`.

## Status

The business accounting workflow is working. Personal finance, automatic transaction understanding, document reading, budgets, bank connections and cloud hosting are **not built yet**. See the [roadmap](docs/roadmap.md).

## Read more

[Architecture](docs/architecture.md) · [Accounting model](docs/accounting-model.md) · [Security](docs/security.md) · [Design decisions](docs/decisions/README.md) · [Deployment](deploy/saas/README.md)
