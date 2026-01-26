## Purpose 
Lists SDK, Frameworks and libraries used to build on this chain.
**Please note, that only web3-specific services are accepted for this category.** Meaning, regular IDEs like `VS Studio` will not be considered for Chain.Love's DB.

## Storage path

`networks/<network_name>/sdk.csv`

## When to add

* SDK/Libraries/Frameworks are **directly** useful for building on this chain.
* Docs/install links are public and maintained.

## Example
```
slug,provider,actionButtons,toolType,programmingLanguage,tag,description,planType,planName,price,trial,starred,dependencies,latestKnownVersion,latestKnownReleaseDate,maintainer,license
algorand-sdk,Algorand,"[""[Docs](https://dev.algorand.co/reference/sdk/sdk-list/)""]",SDK,TBD,"[""Go"",""Java"",""Python"",""JavaScript"",""TypeScript""]","Official SDKs like TypeScript, Python, JavaScript, Java and Go are used for building, testing, and debugging applications on Algorand",Free,,$0,TBD,FALSE,TBD,TBD,TBD,TBD,TBD
blockdaemon-sdk-enterprise,!provider:blockdaemon-sdk-enterprise,,,,,,,,,,,,,,,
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

**Examples**: `Framework`, `Development platform`, `Testing and debugging`, `SDK`, `Library`, `Security and compliance`, `CLI`, `Tool`, `Finance`, `NFT`, `AI`

#### How to choose the tool type

**General rules**:
* One primary type per tool.
* Put secondary roles into `tag`.
* Use `Tool` as a value only if you can't specify any more specific tool type.

##### Tool type definitions

###### AI
Tools that mainy use machine learning or artificial intelligence to improve developers' life.

**Examples**:

###### Security and compliance
Tools focused on protecting systems, data, and users, or ensuring compliance with standards and regulations (e.g. audits, access control, privacy and certifications).

**Examples**: Polyzoa, [Gnosis] Safe

###### Database
Tools for storing, querying, indexing, migrating, or managing structured or unstructured data (e.g. SQL/NoSQL databases, data stores). Rather DBMS, than databases, but theoretically can be either, if relevant.

**Examples**: OrbitDB, TimescaleDB

###### Development platform
End-to-end platforms that provide infrastructure, services, and tooling to build, deploy, and operate applications (e.g. hosting, CI/CD, APIs, dashboards).

**Examples**: Thirdweb

###### NFT
Tools specifically designed for creating, managing, minting, indexing, or interacting with non-fungible tokens and related ecosystems.

**Examples**: Ocean, Rarible, Reservoir, Crossmint, POAP

###### Framework
Opinionated foundations that define structure and patterns for building applications, libraries, or services (e.g. web frameworks, smart contract frameworks).

**Examples**: Truffle, Foundry

###### IDE
Integrated development environments that provide a complete workspace for writing, debugging, and managing code (e.g. editor, debugger, extensions).

**Examples**: Remix

###### Library
Reusable code packages that solve a specific problem or add functionality, intended to be embedded into applications rather than used standalone.

**Examples**: ensjs

###### SDK
Curated sets of libraries, tools, and documentation that simplify building against a specific API, protocol, or platform.

**Examples**: alchemy-sdk, ceramic-sdk, chainbase-sdk

###### Testing and Debugging
Tools used to validate correctness, performance, and reliability of software, or to diagnose and fix issues (e.g. tests, profilers, debuggers, simulators).

**Examples**: jeb-decompiler

###### Tokenomics and staking
Tools for issuing tokens, managing staking, rewards, slashing, and economic models.

**Examples**: decubate tms

###### Finance

Helps with accounting and finance. 
Yes, it is pretty much clear, that Web3 is a finance-oriented technology in general, but the right question to assign dev tool to this category would be: "Do we use it to help accountants do their job better?"

**Examples**: RequestNetwork

##### Common edge cases

- **SDK vs Library**

Usually, SDK is a set of libraries. However, sometimes we see SDKs being called libraries and vice-versa, so general rule is to use the naming the owners use if it exists, otherwise - if there are more than one library it is better to consider it SDK.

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