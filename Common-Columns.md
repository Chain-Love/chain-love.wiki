## `slug`

Unique identifier for the entry.

**Blank**: No

**Format**: text (kebab-case)

**Examples**: `quicknode-mainnet-growth-archive`, `flare-mainnet-public`.

**Tips**:
* Must be unique within a file.
* Include provider + chain for clarity.
* Can't contain spaces

## `actionButtons`

Links to useful resources (website, docs, dashboards).

**Blank**: Yes

**Format**: JSON list

**Examples**: `["[Docs](https://docs.quicknode.com/)"]`

**Tips**:
* Max 2 buttons.
* Use short labels: Docs, Website, GitHub, Buy.
* Do not repeat labels for the same entity
* Link directly to the most relevant page (e.g., provider page for that network).
* **Public** endpoints - `Send Requests` button with direct link.
* **Enterprise** provers - `Contact Sales` button with contact form link.

## `tag`

Search tags.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["JavaScript","Testing"]`

## `starred`

Marks whether a provider is featured.

**Blank**: No

**Format**: TRUE/FALSE (uppercase)

**Examples**: `TRUE`, `FALSE`

**Tips**:
* Default is `FALSE` unless explicitly approved.

## `provider`

Display name of the provider company/organization.

**Blank**: No

**Format**: text

**Examples**: `QuickNode`, `Alchemy`, `Dune`

**Tips**:
* Use canonical official provider name.
* Keep it consistent across all categories/files.
* Do not put offer/product names here.

## `offer`

Offer name or offer reference for inheritance.

**Blank**: No (except provider-only metadata tables)

**Format**: text or `!offer:<slug>` reference

**Examples**: `Growth`, `Bundler`, `!offer:quicknode-growth`

**Tips**:
* Use plain offer name in `references/offers/<category>.csv`.
* Use `!offer:<slug>` in listings when inheriting from references.
* Keep offer naming stable to avoid accidental duplicates.

## `chain`

Service target chain/scope.

**Blank**: No

**Format**: text

**Examples**: `mainnet`, `testnet`

**Tips**:
* Use common names like `mainnet`, `testnet`, `sepolia`.
* Default to `mainnet`/`testnet` unless a chain name (e.g., `sepolia`) is more specific or widely used.
* Do not put this in `""` (quotes) unless strictly necessary.
* Always lowercase in all CSV files.

## `price`

Pricing model.

**Blank**: Yes

**Format**: text

**Examples**: `$0`, `$X/month`, `Custom`

**Tips**:
* Write $0 for free access.
* Keep it short.

## `planType`

Plan/tier category according to Chain.Love's classification.

**Blank**: No

**Format**: text

**Examples**:
- `Public`  - no payments or registration needed;
- `Free` - no payments needed, but you need to register;
- `One-time payment` - pay once, use forever, "lifetime license";
- `Dedicated` - pay monthly, not depending on usage;
- `Pay-As-You-Go` - your payment depends on your usage and does not require you to change plan when usage spikes;
- `Tiered` - your payment depends on your usage, so you have to choose plan that suits your needs in advance;
- `Enterprise` - custom pricing, usually requires "Contact us" or "Talk to sales" to use this plan.

**Tips**:
* Pick from example plans; if none match, choose closest or submit [DBIP (Database Improvement Proposal) issue](https://github.com/Chain-Love/chain-love/issues) to propose adding new option.
* `planType` is the pricing classification; `planName` is the provider-defined name. Determine the classification from the offering, not from its slug or the presence of the word "Enterprise" in its name.
* For global placement of a general Enterprise proposal, follow the [Style Guide placement policy](Style-Guide#global-and-network-specific-placement).

## `planName`

Plan/tier name according to provider's specification. Should be empty if the same as `planType`

**Blank**: Yes

**Format**: text

**Examples**: `Developer`, `Team`, `Growth`, etc.

## `trial`

Trial available.  

**Blank:** No

**Format:** TRUE/FALSE


