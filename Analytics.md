## Purpose

Lists analytics providers that publish dashboards or APIs for chain metrics (e.g., Dune, Messari, IntoTheBlock).

## Storage path

`networks/<network_name>/analytics.csv`

## When to add

- Provider has **chain-specific dashboards or APIs**.
- Exclude personal dashboards without provider backing.

## Example

```csv
slug,provider,chain,dataSources,hasDashboard,availableApis,price,starred,actionButtons
nansen-polygon,Nansen,polygon,"[""Macro Analytics"", ""Wallet Tracking"", ""Portfolio"", ""On-Chain Activity"", ""Bridge Activity""]",TRUE,[],Subscription-based,FALSE,"[""[Dashboard](https://app.nansen.ai/macro/blockchains?chain=polygon)""]"
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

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

### `starred`

See [Common Columns](Common-Columns#starred).

### `actionButtons`

See [Common Columns](Common-Columns#actionButtons).
