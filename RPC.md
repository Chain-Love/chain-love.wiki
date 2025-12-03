## Purpose

Lists managed/public RPC endpoints per provider and plan/node type.

## Storage path

`networks/<network_name>/rpc.csv`

## When to add

* Provider exposes a stable RPC/API for this chain with public URL/docs.

## Example
```csv
slug,provider,plan,nodeType,chain,accessPrice,queryPrice,uptimeSla,bandwidthSla,blocksBehindSla,starred,trial,availableApis,limitations,securityImprovements,monitoringAndAnalytics,regions,verifiedUptime,verifiedLatency,verifiedBlocksBehindAvg,actionButtons,address
1rpc-polygon-free,1RPC,Free,Recent-State,mainnet,0,0,null,null,null,FALSE,FALSE,"[""eth"",""web3"",""net""]","[""20k requests daily cap""]","[""Privacy Protected Relays""]",[],"[""Multiple Regions""]",null,null,null,"[""[Buy](https://www.1rpc.io/#pricing)"", ""[Docs](https://docs.1rpc.io/)""]",
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

### `plan`

Refer to [Common Columns](Common-Columns#plan).

### `nodeType`

Node type by data availability.

**Blank**: No

**Format**: text

**Examples**: `Recent-State`, `Full Archive`, `Custom`

**Tips**:

* In the majority of the cases should be either `Recent-State` or `Full Archive`
* `Custom` is used only if provider provides only an API that is not standard for the RPC nodes of the network. For example - only an API to fetch balance without support for any other methods. Duplicate this information in the `availableApis` column.
* Use other, more specific options only if it is necessary for developers to distinguish between more specific node types.

### `chain`

Refer to [Common Columns](Common-Columns#chain).

### `address`

Owner address to claim provider

**Blank**: Yes

**Format**: `0x...`

**Examples**: `0x0fd8fd1dc8162148cb9413062fe6c6b144335dbf`

**Tips**:
* Add your address to claim ownership (PR subject to KYC).

### `accessPrice`

Monthly access price.

**Blank**: Yes

**Format**: text

**Examples:** `$0`, `$49`, `Custom`

**Tips**:
* Provide information about discounts if available.

### `queryPrice`

Price per 1M requests (or CUs).

**Blank:** Yes 

**Format:** text 

**Examples:** `$0`, `$0.40/1M CUs`

**Tips**:
* Specify unit if not per request (e.g., CUs).

### `uptimeSla`

Stated uptime guarantee.

**Blank:** Yes

**Format:** text

**Examples:** `99.9%`, `99.99%`

**Tips**:
* Use percent format if applicable.

### `bandwidthSla`

Stated bandwidth guarantee.

**Blank:** Yes

**Format:** text

**Examples:** `1G/s`, `10G/s`

### `blocksBehindSla`

Stated maximum lag in blocks.

**Blank:** Yes

**Format:** number

**Examples:** `100`, `200`

### `supportSla`

Stated support commitment.

**Blank:** Yes

**Format:** text

**Examples:** `24h response`, `1h response`

### `trial`

Refer to [Common Columns](Common-Columns#trial).

### `availableApis`

Namespaces/method groups.

**Blank:** Yes

**Format:** JSON list

**Examples:** `["eth","web3","net","debug","trace"]`

**Tips**:
* Use exceptions if helpful (e.g., `"All except eth_call"`).

### `limitations`

Rate limits/quotas.

**Blank:** Yes

**Format:** JSON list

**Examples:** `["12M req/mo","40 rps"]`

**Tips**:
* Express limits with unit and period (e.g., req/s, req/min, per month).

### `securityImprovements`

Security features.

**Blank:** Yes

**Format:** JSON list

**Examples:** `["DDoS Protection","IP Protection"]`

### `monitoringAndAnalytics`

Observability. 

**Blank:** Yes

**Format:** JSON list

**Examples:** `["Usage analytics"]`

### `regions`

Hosting regions.  

**Blank:** Yes

**Format:** JSON list

**Examples:** `["US East","EU West"]`

**Tips**:
* Use `["Global"]` if specific region is unknown or not applicable.

### `verifiedUptime`, `verifiedLatency`, `verifiedBlocksBehindAvg`

Reserved for future use. Leave them blank.

### `starred`
Refer to [Common Columns](Common-Columns#starred).

### `actionButtons`

Refer to [Common Columns](Common-Columns#actionButtons).
