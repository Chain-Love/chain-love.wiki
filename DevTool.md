## Purpose

Lists developer tools used to build/test/debug on this chain (frameworks, SDKs, CLIs, security/testing).

## Storage path

`networks/<network_name>/devTool.csv`

## When to add

* Tool is **directly** useful for building on this chain.
* Docs/install links are public and maintained.

## Example

```csv
slug,provider,actionButtons,toolType,tag,price,planName,planType,description,starred
algokit-cli,AlgoKit,"[""[Docs](https://dev.algorand.co/algokit/algokit-intro/)""]",CLI,"[""Bootstrap"",""Compile"",""Completions"",""Deploy"",""Dispenser"",""Doctor"",""Explore"",""Generate"",""Goal"",""Init"",""LocalNet"",""Project"",""Task""]",
blockdaemon-sdk-enterprise,!provider:blockdaemon-sdk-enterprise,,,,,,,,
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

**Examples**: `Hardhat`, `Foundry`.

### `actionButtons`

Refer to [Common Columns](Common-Columns#actionButtons).

### `toolType`

Primary category.

**Blank**: No

**Format**: text

**Examples**: `Framework`, `Development platform`, `Bundler`, `Testing and debugging`, `SDK`, `Library`, `Security and compliance`, `CLI`, `Tool`, `Finance`, `NFT`, `AI`

#### How to choose the tool type

**General rules**:
* One primary type per tool.
* Put secondary roles into `tag`.
* Use `Tool` as a value only if you can't specify any more specific tool type.

##### Tool type definitions

###### Finance

Helps with accounting and finance. 
Yes, it is pretty much clear, that Web3 is a finance-oriented technology in general, but the right question to assign dev tool to this category would be: "Do we use it to help accountants do their job better?"

Examples: RequestNetwork

###### Framework

Defines application structure and control flow.

**Examples**: TBD

##### Common edge cases

- **SDK vs Library**

TBD

### `tag`

Search tags.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["JavaScript","Testing"]`

### `price`

Refer to [Common Columns](Common-Columns#price).

### `planName`

Refer to [Common Columns](Common-Columns#planName).

### `planType`

Refer to [Common Columns](Common-Columns#planType).

### `description`

What the tool does.

**Blank**: No

**Format**: text

**Examples**: `Framework for building/testing/deploying contracts`

**Tips**:
* Keep it short, prefer one sentence.

### `starred`

Refer to [Common Columns](Common-Columns#starred).