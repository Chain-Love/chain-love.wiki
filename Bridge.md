## Purpose

Lists cross-chain bridges.

## Storage path

`networks/<network_name>/bridge.csv`

## When to add

* Bridge has **live routes to/from** this chain.
* Exclude CEX transfers and inactive/beta-only bridges.

## Example

```csv
slug,provider,chain,technology,supportedChains,assetTypes,price,actionButtons
hop-mainnet-bridge,Hop,mainnet,Liquidity Network,"[\"arbitrum\",\"optimism\"]","[\"ERC-20\",\"Stablecoins\"]",0.1%,"[{\"label\":\"Bridge Now\",\"url\":\"https://app.hop.exchange/\",\"type\":\"external\"}]"
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

### `chain`

Refer to [Common Columns](Common-Columns#chain).

### `technology`

Bridge mechanism/family.

**Blank**: Yes

**Format**: text

**Examples**: `Liquidity Network`, `Hyperlane`, `custom`.

**Tips**:
* Use short, standard terms.
* Avoid marketing language.
* Can match provider name.
* Use `custom` if no standard tech exists.

### `openSource`

Whether core implementation is open source.

**Blank**: No

**Format**: TRUE/FALSE (uppercase)

**Tips**:
* `TRUE` only if **all core components** are public.

### `support`

Official support channels.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["email","helpdesk","discord"]`

**Tips**:
* Lowercase names.
* Include only **official** channels.
* Markdown links allowed.
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `supportedChains`

Chains the bridge connects **to/from** (exclude the `chain` column value).

**Blank**: Yes

**Format**: JSON list

**Examples**: `["mainnet","arbitrum","optimism"]`

**Tips**:
* Use common aliases (e.g., `mainnet`, `sepolia`).
* **Do not include** the `chain` value.
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `availableApis`

Public APIs/endpoints.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["REST","GraphQL","WebSocket"]`

**Tips**:
* List **official/recommended** APIs only.
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `monitoringAndAnalytics`

Built‑in observability.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["Bridge status","Transfer tracker","TVL dashboard"]`

**Tips**:
* Use recognizable feature names.
* Reuse existing wording.
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `additionalFeatures`

Extras beyond core bridging.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["Fast exits","Gasless claims","Refunds"]`

**Tips**:
* Use short, standard terms.
* Avoid marketing language.
* Don’t duplicate other columns.
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `assetTypes`

Supported asset categories.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["ETH","ERC-20","ERC-721"]`

**Tips**:
* Use canonical names.
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `txSpeedSla`

Target transfer time.

**Blank**: Yes

**Format**: text

**Examples**: `Instant`, `<10 min`, `~15–60 min`

**Tips**:
* Use clear qualifiers (`Instant`/`<N min`).

### `throughputSla`

Throughput/capacity.

**Blank**: Yes

**Format**: text

**Examples**: `100 tx/s`, `10k transfers/day`

**Tips**:
* Include unit + period.

### `price`

See [Common Columns](Common-Columns#price).

### `economicalSecurity`

Economic security present (e.g., insurance).

**Blank**: No

**Format**: TRUE/FALSE (uppercase)

**Examples**: `TRUE`, `FALSE`

### `economicalSecurityNote`

How economic security works.

**Blank**: Yes

**Format**: text

**Examples**: `Slashing`, `Insurance for paid users`

**Tips**:
* Keep concise and factual.

### `auditsPerformed`

Security audits.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["Trail of Bits (Jul 2024)","OpenZeppelin (Sep 2024)"]`

**Tips**:
* Prefer `Auditor (Mon YYYY)`.
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `decentralizationModel`

Transfer model.

**Blank**: Yes

**Format**: text

**Examples**: `Decentralized`, `Hybrid`, `Centralized`

### `sdk`

Official SDK languages.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["JavaScript","TypeScript","Solidity","Python"]`

**Tips**:
* List **language names**, not package names.
* Include **official/maintained** SDKs only.
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `starred`

See [Common Columns](Common-Columns#starred).

### `actionButtons`

See [Common Columns](Common-Columns#actionButtons).
