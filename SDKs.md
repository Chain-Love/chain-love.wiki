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

Direct, required package/module prerequisites that the SDK user must install or supply separately for the use represented by this row. This is a discovery aid, not a complete dependency manifest or a compatibility matrix.

**Blank**: Yes. In a canonical offer, blank means prerequisites have not been verified. In a referenced listing, blank inherits the canonical value.

**Format**: JSON list of unique, non-empty package/module identifiers, without versions, version ranges, release tags, URLs or explanatory text. Preserve the official identifier, including npm scopes, Maven coordinates and Go module paths. Do not remove digits that are part of the identifier (for example the `/v2` in a Go module path).

**Examples** (identifiers only; not claims about a particular SDK): `["@solana/web3.js", "viem"]`, `["org.web3j:core"]`, `["github.com/example/module/v2"]`.

#### What to include

- Only prerequisites explicitly required by official installation/setup documentation or non-optional peer declarations for the row's documented use. Required peers describe the consuming project's host requirements and remain eligible even if a package manager installs them automatically (for example [npm v7 and later](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#peerdependencies)). Check optional-peer metadata before including a peer.
- A directly required package that the user must provide separately, even if that package is not Web3-specific. A runtime manifest entry alone does not establish that separate installation is required.
- For a row explicitly representing a particular integration, only the prerequisites required for that integration. Do not mix prerequisites from unrelated optional features into a general SDK row.

#### What to exclude

- Internal runtime dependencies installed automatically with the SDK that require no separate user action. Required peers remain eligible as explained above.
- Transitive dependencies, development/test/build dependencies, and optional dependencies or integrations outside the row's documented use.
- Copies of complete `package.json`, lockfile, `go.mod`, or other manifest dependency lists without verifying the scope above. A declaration being direct does not by itself make it eligible.
- The SDK package itself, install commands, platform/runtime version requirements, and prose. Keep setup details in official documentation.

#### Versions and evidence

Do not enter a latest, exact, pinned or minimum version, a range, or a release tag in this field, even when upstream publishes a requirement. For example, an upstream requirement `peer-lib >=2 <3` is stored as `"peer-lib"` only if it meets the inclusion rule. Do not replace the full range with `2`: that loses the upper bound and can misstate compatibility.

Link to the official installation/compatibility documentation from `actionButtons` within its existing two-button limit. Cite the specific documentation or manifest used as evidence in the PR, including its release/tag/commit when applicable. A newer upstream release alone is not a reason to reject a PR or refresh versionless identifiers; update the list when verified prerequisite identities or their relevance change.

This field remains manually maintained. Full manifests and version constraints, if needed in future, require a separately designed automation-owned representation tied to a specific SDK release; do not add them to `dependencies` or manually populate the reserved release metadata fields below.

#### Empty values and overrides

- Canonical blank: not verified or unknown. Do not guess a list or use `TBD` or the literal `null` as a substitute.
- `[]`: verified that there are no prerequisites under this definition. An empty runtime dependency list alone does not establish this; check required peers and official setup requirements too.
- Listing blank: inherit from the referenced offer. A non-blank list, including `[]`, replaces the entire inherited list; lists are not merged. Use an override only for a verified network-specific difference, with evidence. Remove redundant overrides.

See [Merge behavior](References-Syntax#merge-behavior).

#### Example of applying the rule

Suppose official setup documentation requires users to install `@scope/peer` and `peer-lib` separately, with compatibility requirements `^1.5.0` and `>=2 <3`. The SDK also installs an internal helper automatically and has a test runner as a development dependency. The correct value is:

```json
["@scope/peer", "peer-lib"]
```

The same cell escaped for CSV is:

```csv
"[""@scope/peer"",""peer-lib""]"
```

Exclude the helper and test runner. Keep the full compatibility requirements in the linked upstream documentation, not in this field.

#### Dependency migration plan

1. Inventory all non-blank `dependencies` cells in `references/offers/sdks.csv`, `listings/all-networks/sdks.csv` and every network's `sdks.csv`. Record the file, slug, old value, official evidence and proposed disposition for each row. Search overlapping open PRs before preparing data changes.
2. Review each list against official setup documentation and required peer declarations. Keep only eligible, verified identifiers and remove their version syntax; preserve identifier components such as scopes and Go `/v2` paths. Remove ineligible entries, not just their versions. Resolve aliases, platform conditions and optional features from sources rather than by blind string splitting. Leave canonical cells blank if the prerequisites cannot be verified; use `[]` only for verified absence. Explain cleared values in the migration PR.
3. Edit canonical offers first, then inspect all consuming listings for stale or redundant overrides. Keep only justified network-specific differences and verify the final hydrated list; do not copy canonical lists into every listing.
4. Align the Wiki, contributor/agent instructions, PR checklist and `json-tools` column/schema descriptions. Initially enforce the new rule in review for new or changed dependency cells, including open PRs; unrelated edits do not need to migrate legacy cells. Any future automated check must distinguish identifiers from version syntax and must not block all contributions on existing legacy values. Enable a repository-wide hard check only after migration. Format checks cannot prove that a package is a separately installed prerequisite.
5. Migrate in reviewable batches with sources and per-row dispositions. Run `validate_csv.py`, `csv_to_json.py` and `validate.py` from `json-tools`; compare hydrated outputs before and after, confirming that only intended dependency values change and reserved metadata stays untouched. A migration is complete only after every inventoried row is accounted for and no noncompliant dependency overrides remain.

### `latestKnownVersion`, `latestKnownReleaseDate`, `maintainer` and `license`
Exists only in resulting JSONs.
Fields reserved for automation scripts from Chain.Love team - fetching this information from the action buttons link.
Can't be modified manually.
