## Purpose

Lists oracle providers delivering on‑chain feeds/services for this chain (price feeds, VRF, etc.).

## Storage path

`networks/<network_name>/oracle.csv`

## When to add

* Provider has **live feeds/contracts** or official support for this chain.

## Example

```csv
slug,provider,chain,technology,accessPrice,queryPrice,starred,availableApis,monitoringAndAnalytics,additionalFeatures,dataTypes,decentralizationModel,economicalSecurity,economicalSecurityNote,sdk,auditsPerformed,actionButtons
chainlink-mainnet,Chainlink,mainnet,Decentralized Oracle Network,0,0,TRUE,"[""Price Feeds"", ""VRF"", ""CCIP""]","[""Dashboard"", ""Uptime Monitoring"", ""Node Stats""]","[""Decentralized data aggregation"", ""cross-chain communication""]","[""Price Feeds"", ""Randomness"", ""Cross-chain Data""]",Decentralized,TRUE,"Uses decentralized oracle nodes, staking, and reputation system","[""JavaScript SDK"", ""Solidity""]","[""Multiple audits by Trail of Bits (2020)"", ""Least Authority (2021)"", ""ConsenSys Diligence; ongoing security reviews""]","[""[POL/USD](https://data.chain.link/streams/pol-usd)"", ""[Docs](https://docs.chain.link/)""]"
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

### `chain`

Refer to [Common Columns](Common-Columns#chain).

### `technology`

Oracle tech/product family.

**Blank**: Yes

**Format**: text

**Examples**: `Chainlink`, `RedStone`, `Custom`

### `accessPrice`

Monthly access price.

**Blank**: Yes

**Format**: text

**Examples**: `$0`, `$49`, `Custom`

### `queryPrice`

Price per 1M requests (or CUs).

**Blank**: Yes

**Format**: text

**Examples**: `$0`, `$0.40/1M CUs`

### `dataTypes`

Types of data delivered.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["Asset Prices","Randomness","NFT Floor Prices","FIL/USD"]`

**Tips**:
* Prefer specific feeds if known.

### `decentralizationModel`

Fetch and delivery model.

**Blank**: Yes

**Format**: text

**Examples**: `Decentralized`, `Hybrid`, `Centralized`

### `economicalSecurity`

Economic security present (e.g., insurance).

**Blank**: Yes

**Format**: TRUE/FALSE

### `economicalSecurityNote`

How protection works.

**Blank**: Yes

**Format**: text

**Examples**: `Slashing`, `Insurance for paid users`

### `sdk`

Official SDK languages.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["Solidity","JavaScript"]`

### `availableApis`

Exposed APIs.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["REST","GraphQL"]`

### `monitoringAndAnalytics`

Built-in observability features.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["Usage analytics"]`

### `additionalFeatures`

Notable extra features.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["Email support"]`

### `auditsPerformed`

Security audits.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["Trail of Bits (Jul 2024)"]`

### `starred`
Refer to [Common Columns](Common-Columns#starred).

### `actionButtons`
Refer to [Common Columns](Common-Columns#actionButtons).
