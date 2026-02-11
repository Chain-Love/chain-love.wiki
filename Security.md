## Purpose

Services (previously known as DevTools) serve as a "purgatory" for services that are important to know about when working in Web3, but that doesn't have it's own unique category.
**Please note, that only web3-specific services are accepted for this category.**

## Storage path

`networks/<network_name>/security.csv` - for [references](Provider-References-&-Offchain) and network-focused security tools
`providers/security.csv` - for multi-chain security tools.
`offchain/security.csv` - for chain-agnostic security tools.

## When to add

* Tool is **directly** useful for building on this chain.
* Docs/install links are public and maintained.

## Example

```csv
slug,provider,actionButtons,tag,description,planType,planName,price,trial,starred,toolType,deliveryType,executionEnvironment,coverage,compliance
echidna,Echidna,"[""[Website](https://github.com/crytic/echidna)""]","[""Smart contract security"",""Fuzzing""]","Open-source property-based fuzzer for Ethereum smart contracts",Free,,$0,FALSE,FALSE,smart contract security,CLI,,"[""smart contracts""]",
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

**Examples**: `Hardhat`, `Foundry`.

### `actionButtons`

Refer to [Common Columns](Common-Columns#actionButtons).

### `tag`

Refer to [Common Columns](Common-Columns#tag).

### `description`

What the tool does.

**Blank**: No

**Format**: text

**Examples**: `Open-source property-based fuzzer for Ethereum smart contracts`

### `price`

Refer to [Common Columns](Common-Columns#price).

### `planName`

Refer to [Common Columns](Common-Columns#planName).

### `planType`

Refer to [Common Columns](Common-Columns#planType).

### `trial`

Refer to [Common Columns](Common-Columns#trial).

### `starred`

Refer to [Common Columns](Common-Columns#starred).

### `toolType`

Security tool primary category.

**Blank**: Yes

**Format**: text

**Examples**: `Audits`, `Compliance checker`.

**Tips**:

- Create additional category beyond one mentioned in examples only if you are absolutely sure that that none of the existing categories fits in, and explain its necessity in your PR.

### `deliveryType`

How the tool is delivered/used.

**Blank**: Yes

**Format**: text

**Examples**: `CLI`, `Web app`, `API`, `SDK`

**Tips**:

- Create additional deliveryType beyond one mentioned in examples only if you are absolutely sure that that none of the existing categories fits in, and explain its necessity in your PR.

### `executionEnvironment`

If it is limited by specific environment - point it here.

**Blank**: Yes

**Format**: text

**Examples**: `EVM`, `Substrate`, `Rust`, etc.

### `coverage`

What it covers / protects.

**Blank**: Yes

**Format**: JSON list

**Examples**: `"[""smart contracts""]"`, `"[""token standards"",""DeFi protocols""]"`

### `compliance`

Compliance/security standards or frameworks supported.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["SOC 2"]`, `["ISO 27001"]`