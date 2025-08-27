## Purpose

Lists managed indexing/query platforms that support this chain (deploy/query subgraphs or equivalent).

## Storage path

`networks/<network_name>/indexing.csv`

## When to add

* Platform supports **deploying or querying** indexes for this chain.
* Exclude pure analytics dashboards.

## Example
```csv
slug,provider,chain,address,technology,plan,trial,accessPrice,queryPrice,starred,availableApis,limitations,securityImprovements,monitoringAndAnalytics,regions,additionalFeatures,verifiedUptime,verifiedLatency,verifiedBlocksBehindAvg,actionButtons,uptimeSla,bandwidthSla,blocksBehindSla,supportSla
subquery-polygon-free,SubQuery,mainnet,null,Decentralized Data Indexing,Free,FALSE,0,0,FALSE,"[""GraphQL"",""SQL""]","[""Rate limits apply""]","[""Decentralized storage"",""IP Protection""]","[""Data lake logs"",""Usage analytics""]","[""Global""]","[""ETL query stack"",""Decentralized indexing"",""Discord support""]",null,null,null,"[""[Buy](https://subquery.network/indexer)"", ""[Docs](https://subquery.network/doc/indexer/quickstart/quickstart_chains/polygon.html)""]",NULL,NULL,NULL,NULL
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

### `chain`

Refer to [Common Columns](Common-Columns#chain).

### `address`

Address to claim ownership.

**Blank**: Yes

**Format**: text

**Examples**: `0x0fd8fd1dc8162148cb9413062fe6c6b144335dbf`

### `technology`

Indexing tech/product family.

**Blank**: Yes

**Format**: text

**Examples**: `The Graph`, `Subsquid`

### `plan`

Refer to [Common Columns](Common-Columns#plan).

### `trial`

Refer to [Common Columns](Common-Columns#trial).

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

Trial available.  

**Blank:** False

**Format:** TRUE/FALSE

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
