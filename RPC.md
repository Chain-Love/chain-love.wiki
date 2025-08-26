## Purpose

Lists managed/public RPC endpoints per provider and plan/node type.

## Storage path

`networks/<network_name>/rpc.csv`

## When to add

* Provider exposes a stable RPC/API for this chain with public URL/docs.

## Example
```csv
slug,provider,plan,nodeType,chain,address,accessPrice,queryPrice,availableApis,limitations,securityImprovements,monitoringAndAnalytics,regions,verifiedUptime,verifiedLatency,verifiedBlocksBehindAvg,uptimeSla,bandwidthSla,blocksBehindSla,supportSla,trial,starred,actionButtons
quicknode-mainnet-growth-archive,QuickNode,Pay-As-You-Go,Full Archive,mainnet,NULL,$49,"$10-24.8 per 1M requests","["eth","net","web3","debug"]","["12M req/mo","40 rps"]","["DDoS Protection","IP Protection"]","["Usage analytics"]","["US East","EU West"]",NULL,NULL,NULL,99.9%,1G/s,100,"24h response",TRUE,FALSE,"[{"label":"Docs","url":"https://www.quicknode.com/docs","type":"external"}]"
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

**Examples**: `Recent-State`, `Full Archive`

**Tips**:

* Use only `Recent-State`/`Full Archive` unless approved.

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
