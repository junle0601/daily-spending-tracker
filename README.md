# Daily Spend Tracker

A personal finance tracker for monthly planning, not just recording.

**Goal:** review my finances regularly and plan ahead so I hit my targets.

## What v1 does
- Monthly allocation: net income, savings, investment and itemised commitments (with month-on-month comparison)
- Daily pacing with the last day taking the unassigned percentage (see the pacing edge case in the product rules)
- Spending entries with date, category, amount and note
- Dashboard: today's balance, actual vs target to date, RR, DSR, full-month remaining, category split
- Heatmap by date and category, with drill-down to the individual entries
- Every month is its own record; undo, resets, import/export

## Run locally
Open `index.html` in a browser. No build step.

Data is stored in the browser (localStorage). Use **Data > Export raw data > Full backup (JSON)** to back it up regularly.

## Project documentation

- [Codex handoff and verification](AGENTS.md)
- [Product rules and worked example](docs/product.md)
- [Architecture, storage and imports](docs/architecture.md)

## Roadmap
| Version | Theme |
|---|---|
| v1 | Plan and track: allocation, tracking, pacing (current) |
| v2 | Accounts and payment channels, edit entries, MoM comparison |
| v3 | AI pacing projection from past months |
| v4 | Personal financial advisor: start-of-month, mid-month and month-end reviews |

Development plan: database link, app packaging, security protocol.
