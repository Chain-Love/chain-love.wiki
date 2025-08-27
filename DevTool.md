## Purpose

Lists developer tools used to build/test/debug on this chain (frameworks, SDKs, CLIs, security/testing).

## Storage path

`networks/<network_name>/devTool.csv`

## When to add

* Tool is **directly** useful for building on this chain.
* Docs/install links are public and maintained.

## Example

```csv
slug,tag,provider,toolType,price,description,starred,actionButtons
arbitrum-sdk,"[""TypeScript"",""Bridge SDK""]",!provider:arbitrum-sdk,,,,TRUE,"[""[Docs](https://docs.arbitrum.io/sdk/introduction)""]"
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

**Examples**: `Hardhat`, `Foundry`.

### `toolType`

Primary category.

**Blank**: No

**Format**: text

**Examples**: `Framework`, `SDK`, `Library`, `Testing`, `Security`, `CLI`

**Tips**:
* One primary type per tool.
* Put secondary roles into `tag`.

### `tag`

Search tags.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["JavaScript","Testing"]`

### `price`

Refer to [Common Columns](Common-Columns#price).

### `description`

What the tool does.

**Blank**: No

**Format**: text

**Examples**: `Framework for building/testing/deploying contracts`

**Tips**:
* Keep it short, prefer one sentence.

### `starred`

Refer to [Common Columns](Common-Columns#starred).

### `actionButtons`

Refer to [Common Columns](Common-Columns#actionButtons).
