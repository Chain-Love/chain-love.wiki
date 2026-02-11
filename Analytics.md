## Purpose

Lists analytics providers that publish dashboards or APIs for chain metrics (e.g., Dune, Messari, IntoTheBlock).

## Storage path

`networks/<network_name>/analytics.csv` - for [references](Provider-References-&-Offchain) and network-focused analytics tools
`providers/analytics.csv` - for multi-chain analytics tools.
`offchain/analytics.csv` - for chain-agnostic analytics tools.

## When to add

- Provider has **chain-specific dashboards or APIs**.
- Exclude personal dashboards without provider backing.

## Example

```csv
slug,provider,actionButtons,chain,dataSources,hasDashboard,availableApis,price,planName,planType,starred
algorand-metrics-dashboard-mainnet,Algorand,"[""[Dashboard](https://algorand.co/metrics)""]",mainnet,"[""Transactions"",""Network Metrics"",""Active Addresses"",""Block Data"",""Performance Metrics""]",TRUE,"[""Real-time Metrics API"",""Network Status API""]",$0,,Free,FALSE
cryptoquant-mainnet,!provider:cryptoquant,"[""[Dashboard](https://cryptoquant.com/asset/algo/summary)""]",mainnet,,,,,,,
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

### `actionButtons`

See [Common Columns](Common-Columns#actionButtons).

### `chain`

Refer to [Common Columns](Common-Columns#chain).

### `dataSources`

List the main types of metrics the provider offers.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["Transactions","Active Users","Token Price"]`

**Tips**:
* Use short, standard names (e.g., `Transactions`, `TVL`).

### `hasDashboard`

Dashboards exist and are accessible.

**Blank**: No

**Format**: TRUE/FALSE

**Examples**: `TRUE`, `FALSE`

### `availableApis`

APIs available.

**Format**: JSON list

**Examples**: `["REST"]`

### `price`

See [Common Columns](Common-Columns#price).

### `planName`

Refer to [Common Columns](Common-Columns#planName).

### `planType`

Refer to [Common Columns](Common-Columns#planType).

### `starred`

See [Common Columns](Common-Columns#starred).