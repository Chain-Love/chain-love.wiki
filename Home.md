## What is this repository?

This repository documents blockchain service providers (RPCs, wallets, explorers, analytics, bridges, etc.) in a structured way. The goal is to build a **clean, comparable dataset** that developers and researchers can rely on.

Each service type has its own table with predefined columns. Contributors should follow the rules for each table to keep the data consistent and accurate.

The repository follows this model:

`provider -> offer -> listing`

- `references/providers/providers.csv` stores provider identity and metadata.
- `references/offers/<category>.csv` stores canonical offers.
- `listings/specific-networks/<network>/<category>.csv` stores network-specific listings.
- `listings/all-networks/<category>.csv` stores listings propagated to all networks.

## How to Contribute

1. Pick the correct category CSV (for example APIs, Wallets, Bridges, MCP Servers).
2. Read the [Style Guide](Style-Guide) for general guidelines.
3. Read that table’s page for column definitions.
4. Fill rows according to the rules.
5. Submit a PR.

## How to Consume

Visit [chain.love](https://chain.love/) for human access.

For programmatic access, use the repository's
[GitHub Releases](https://github.com/Chain-Love/chain-love/releases).
Releases contain generated network-specific datasets in multiple formats:

- `<network>.json` — JSON dataset
- `<network>-ndjson.tar.gz` — compressed NDJSON dataset
- `<network>.db.tar.gz` — compressed SQLite database

To always download the most recent version of an asset, use GitHub's
`releases/latest/download` URL. For example:

`https://github.com/Chain-Love/chain-love/releases/latest/download/algorand.json`

Replace `algorand` with the desired network slug.

## Navigation

### General Guides
* [Style Guide](Style-Guide)
* [References Syntax](References-Syntax)
* [Common Columns](Common-Columns)


### Tables
* [Analytics](Analytics)
* [Bridges](Bridges)
* [Services (previously known as DevTool)](Services)
* [Databases & Storages](Storages)
* [Frameworks, libraries, SDKs](SDKs)
* [Explorers](Explorers)
* [Faucets](Faucets)
* [Oracles](Oracles)
* [RPC, Explorers and custom Web3 APIs](APIs) (According to [#333](https://github.com/Chain-Love/chain-love/pull/333) RPC & Indexing categories merged into API.)
* [Everything related to security](Security) in web3
* [MCP servers](MCP-Servers) — Model Context Protocol servers for Web3 tooling and AI clients
* [On&Off-ramp solutions](Ramps)
* [Platforms](Platforms) - suite of software tools, services, and infrastructure in one place, designed to enable developers to build, test, and deploy applications efficiently
* [Wallets](Wallets)
