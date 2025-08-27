## Purpose

Lists official/community **testnet** faucets for this chain.

## Storage path

`networks/<network_name>/faucet.csv`

## When to add

* Faucet is reliable and tied to this chain/testnet.
* Avoid spammy/nonfunctional sites.

## Example

```csv
slug,provider,chain,requiresLogin,hasCaptcha,requiredMainnetBalance,price,dripLimitAmount,dripLimitPeriod,additionalNotes,starred,actionButtons
polygon-official-amoy-faucet,Polygon,amoy,FALSE,TRUE,null,0,0.2 AMOY,24h,"[""Official Polygon faucet (Amoy)""]",FALSE,"[""[Get POL](https://faucet.polygon.technology/)""]"
```

### `slug`
Refer to [Common Columns](Common-Columns#slug).

### `provider`
Refer to [Common Columns](Common-Columns#provider).

### `chain`
Refer to [Common Columns](Common-Columns#chain).

### `requiresLogin`

Auth required to claim.

**Blank**: No

**Format**: TRUE/FALSE

### `hasCaptcha`

Human‑verification present.

**Blank**: No

**Format**: TRUE/FALSE

### `requiredMainnetBalance`

Funds on mainnet required to claim.

**Blank**: Yes

**Format**: text

**Examples**: `10 ETH`, `0.1 LINK`

### `price`
Refer to [Common Columns](Common-Columns#price).

### `dripLimitAmount`

Max per claim/period.

**Blank**: Yes

**Format**: text

**Examples**: `0.1 ETH`, `100 tokens`

### `dripLimitPeriod`

Period for limits.

**Blank**: Yes

**Format**: text

**Examples**: `24h`, `per day`

### `additionalNotes`

Extra requirements/instructions.

**Blank**: Yes

**Format**: text

**Examples**: `Twitter task required`

### `starred`
Refer to [Common Columns](Common-Columns#starred).

### `actionButtons`
Refer to [Common Columns](Common-Columns#actionButtons).
