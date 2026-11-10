## Purpose 
Lists SDK, Frameworks and libraries used to build on this chain.
**Please note, that only web3-specific services are accepted for this category.** Meaning, regular IDEs like `VS Studio` will not be considered for Chain.Love's DB.

## Storage path

`references/offers/sdks.csv` - canonical source for all new offers (including offers only exist one network).
`listings/specific-networks/<network_name>/sdks.csv` - use `!offer:<slug>` references and only specify network-specific overrides when needed.
`listings/all-networks/sdks.csv` - use for entries that should propagate to all network JSON outputs.

## When to add
* SDK/Libraries/Frameworks are **directly** useful for building on this chain.
* Docs/install links are public and maintained.
* SDK is not marked anywhere as deprecated.
## Example

Illustrative excerpts showing identity, dependencies and inheritance; the names are fictional. Real contributions must keep the full header of the existing CSV and fill all required fields.

Canonical offer (`references/offers/sdks.csv`):

```csv
slug,provider,offer,dependencies
example-sdk,Example Provider,Example SDK,"[""@scope/peer"",""peer-lib""]"
```

Listing (blank `dependencies` inherits the canonical list):

```csv
slug,provider,offer,dependencies
example-network-sdk,,!offer:example-sdk,
```
## Columns
### `slug`
Refer to [Common Columns](Common-Columns#slug).
### `provider`
Refer to [Common Columns](Common-Columns#provider).
**Examples**: `Hardhat`, `Foundry`.
### `actionButtons`
Refer to [Common Columns](Common-Columns#actionButtons).
**Tips**
* At least 1 of 2 buttons must lead to an official source where the library can be downloaded - GitHub, NPM registry, etc.
### `toolType`
Primary category. Should be one of the 4 types listed below, but may be something else entirely if necessary.
**Blank**: No
**Format**: text
**Examples**: `Framework`, `SDK`, `Library`, `Programming Language`
#### How to choose the tool type
**General rules**:
* One primary type per tool.
* Put secondary roles into `tag`.
##### Common edge cases
- **SDK vs Library**
Usually, SDK is a set of libraries. However, sometimes we see SDKs being called libraries and vice-versa, so general rule is to use the naming the owners use if it exists, otherwise - if there are more than one library it is better to consider it SDK.
### `programmingLanguage`
What programming language this entity is for?
**Blank**: No
**Format**: text
**Examples**: GoLang, JavaScript
**Tips**:
* If there is a library/sdk/framework that can be used across several programming languages we suggest creating separate entity for each of them.
* It looks a bit strange, but yes, if `toolType` is "Programming Language", then `programmingLanguage` will likely be the same as provider name.
### `tag`
Refer to [Common Columns](Common-Columns#tag).
### `description`
What the tool does.
**Blank**: No
**Format**: text
**Examples**: `Framework for building/testing/deploying contracts`
**Tips**:
* Keep it short, prefer one sentence.
### `planType`
Refer to [Common Columns](Common-Columns#planType).
### `planName`
Refer to [Common Columns](Common-Columns#planName).
### `price`
Refer to [Common Columns](Common-Columns#price).
### `trial`
Refer to [Common Columns](Common-Columns#trial).
### `starred`
Refer to [Common Columns](Common-Columns#starred).
### `dependencies`

Required peer dependencies and direct package/module prerequisites that users must provide separately, verified against official setup documentation or required peer declarations.

**Blank**: Yes  
**Format**: JSON list of unique package/module identifiers.

- Use identifiers only, without versions, ranges, release tags or URLs — including when upstream specifies a minimum version.
- Exclude internal runtime dependencies, transitive dependencies, dev/test/build dependencies and unrelated optional integrations. Required peers remain eligible even if installed automatically.
- Leave blank if unverified; use `[]` only for verified absence of prerequisites. In listings, blank inherits the canonical value.

**Example**: if setup requires `peer-lib >=2 <3` and `@scope/peer ^1.5`, write `["peer-lib", "@scope/peer"]`. Keep compatibility requirements in the linked official documentation.

### `latestKnownVersion`, `latestKnownReleaseDate`, `maintainer` and `license`
Exists only in resulting JSONs.
Fields reserved for automation scripts from Chain.Love team - fetching this information from the action buttons link.
Can't be modified manually.
