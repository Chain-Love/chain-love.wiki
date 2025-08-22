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
dune-mainnet,Dune Analytics,mainnet,"[\"Transactions\",\"Gas Usage\"]",TRUE,[],$0,FALSE,"[{\"label\":\"Dashboard\",\"url\":\"https://dune.com/ethereum\",\"type\":\"external\"}]"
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
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `hasDashboard`

Dashboards exist and are accessible.

**Blank**: No

**Format**: TRUE/FALSE (uppercase)

**Examples**: `TRUE`, `FALSE`

### `availableApis`

APIs available.

**Format**: JSON list

**Examples**: TODO

**Tips**:
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

### `starred`

See [Common Columns](Common-Columns#starred).

### `actionButtons`

See [Common Columns](Common-Columns#actionButtons).
