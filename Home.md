# Dosh

**Dosh** is a self-hosted, zero-based envelope budgeting app. It runs as a single Docker container with a SQLite database and supports multiple users (admin and read-only), weekly budget periods (Sunday–Saturday or Monday–Sunday), and a full transaction management workflow.

## Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | Docker setup, environment variables, docker-compose example |
| [Getting Started](Getting-Started) | First run, setup wizard, adding accounts, budget categories and transactions |
| [Budget](Budget) | Budget periods, categories, groups, covers, sweeps, roll forwards, and balance logic |
| [Transactions](Transactions) | Adding transactions, splits, transfers, investments, receipts, bulk edit and filters |
| [Accounts](Accounts) | Account types, starting balances, reconciliation, goals, closing accounts |
| [CSV Import](CSV-Import) | Column mapping, duplicate detection, rules on import |
| [Rules Engine](Rules-Engine) | Conditions, actions, AND/OR logic, rule order and conflicts, running rules |
| [Reports](Reports) | Portfolio (Net Worth, Portfolio Breakdown, Account Balances, Goals, Investments) and Cashflow (Spending, Overspend, Income, In vs Out, Payees) |
| [Settings](Settings) | Week start day, date format, users and roles, audit log, read-only API token |
| [API Reference](API-Reference) | All REST API endpoints, including the read-only API |
| [Contributing](Contributing) | Dev setup, code standards, git workflow |

## Quick Start

```yaml
# docker-compose.yml
services:
  dosh:
    image: grumnuts/dosh:latest
    ports:
      - "3000:3000"
    volumes:
      - dosh_data:/data
    environment:
      SECRET_KEY: your-secret-key-here
      TZ: Australia/Sydney

volumes:
  dosh_data:
```

```bash
docker compose up -d
```

Then open **http://localhost:3000** — the setup wizard will guide you through creating your first user and accounts.

## Tech Stack

- **Backend:** Fastify + TypeScript + SQLite
- **Frontend:** React + Vite + TailwindCSS + TanStack Query
- **Deployment:** Single Docker container (amd64 + arm64)
