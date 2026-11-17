# Greedy Collector

Greedy Collector is a local research application for examining public blockchain records and related public sources. It brings bounded searches, transaction histories, relationship views, monitoring, and case notes into one interface. It is intended to help an analyst organize leads and preserve where information came from.

## What it does

- Retrieves read-only account and transaction records from configured public-data providers, then normalizes them for review across supported networks.
- Shows stored transaction relationships and bounded fund-flow paths. A connection between addresses does not establish who owns them or why a transfer occurred.
- Supports analyst-initiated public-source searches, source attribution, monitoring baselines, and locally stored cases and reports.
- Records source provenance, coverage limits, and uncertainty. Rule-based risk indicators are review aids, not findings of wrongdoing.

**Built with:** Python, FastAPI, SQLAlchemy, SQLite, JavaScript, and HTML/CSS. The application needs configured providers for some live lookups; provider coverage and history can be incomplete.

## Screenshots

These four screenshots come from an isolated automated browser audit using synthetic records. They contain no real investigative case data.

### 1. Wallet search

![Greedy Collector wallet search](01-wallet-search.png)

### 2. Public-ledger results

![Synthetic wallet transaction results and risk context](02-wallet-results.png)

### 3. Fund-flow review

![Synthetic bounded fund-flow path](03-fund-flow.png)

### 4. Case workspace

![Synthetic local case workspace](04-case-workspace.png)
