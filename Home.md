# Chain Service Providers Database Wiki

## What is this repository?

This repository documents blockchain service providers (RPCs, wallets, explorers, analytics, bridges, etc.) in a structured way. The goal is to build a **clean, comparable dataset** that developers and researchers can rely on.

Each service type has its own table with predefined columns. Contributors should follow the rules for each table to keep the data consistent and accurate.

## How to Contribute

1. Pick the correct table for your provider (e.g., if adding an RPC endpoint - use the `rpc.csv` table).
2. Read that table’s page for column definitions.
3. Fill rows according to the rules (booleans = `TRUE/FALSE`, JSON must be valid, names must match existing ones, etc.).
4. Validate JSON with [jsonformatter.org](https://jsonformatter.org/).
5. Submit a PR.

## General Recommendations

- Avoid marketing fluff (TODO: clarify what does it mean exactly).
- Always ask: "Would this be useful for a developer?"
- Avoid duplicating information (TODO: add link to `!provider:` usage).
- For new columns or categories, open a GitHub Issue (TODO: we need a template for that).

## Navigation

* [Analytics](Analytics)
* [Bridge](Bridge)
* [DevTool](DevTool)
* [Explorer](Explorer)
* [Faucet](Faucet)
* [Indexing](Indexing)
* [Oracle](Oracle)
* [RPC](RPC)
* [Wallet](Wallet)
