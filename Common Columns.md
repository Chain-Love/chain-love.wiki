## `slug`

Unique identifier for the entry.

**Blank**: No

**Format**: text (kebab-case)

**Examples**: `quicknode-mainnet-growth-archive`, `flare-mainnet-public`.

**Tips**:
* Must be unique within a file.
* Include provider + chain for clarity.

## `actionButtons`

Links to useful resources (website, docs, dashboards).

**Blank**: Yes

**Format**: JSON list of {label, url, type}

**Examples**: `[{"label": "Docs", "url": "https://docs.quicknode.com/", "type": "external"}]`

**Tips**:
* Max 2 buttons.
* Use short labels: Docs, Website, GitHub, Buy.
* Link directly to the most relevant page (e.g., provider page for that network).
* Type = `external` (only Chain.Love uses `internal`).
* **Public** endpoints - `Send Requests` button with direct link.
* **Enterprise** provers - `Contact Sales` button with contact form link.
* Validate JSON (e.g., at [jsonformatter.org](https://jsonformatter.org/)).

## `starred`

Marks whether a provider is featured.

**Blank**: No

**Format**: TRUE/FALSE (uppercase)

**Examples**: `TRUE`, `FALSE`

**Tips**:
* Default is `FALSE` unless explicitly approved.

## `provider`

Display name of the service provider.

**Blank**: No

**Format**: text

**Examples**: `Dune Analytics`, `Messari`

**Tips**:
* Use official name.
* Same name across networks.

## `chain`

Service target chain/scope.

**Blank**: No

**Format**: text

**Examples**: `mainnet`, `testnet`

**Tips**:
* Use common names like `mainnet`, `testnet`, `sepolia`.
* Default to `mainnet`/`testnet` unless a chain name (e.g., `sepolia`) is more specific or widely used.

## `price`

Pricing model.

**Blank**: Yes

**Format**: text

**Examples**: `$0`, `$X/month`, `Custom`

**Tips**:
* Write $0 for free access.
* Write "Subscription-based" if pricing is by subscription.
* Keep it short.

### `plan`

Plan/tier.

**Blank**: No

**Format**: text

**Examples**: `Free`, `Pay-As-You-Go`, `Enterprise`, `Dedicated`

**Tips**:
* Pick from example plans; if none match, choose closest or submit issue/PR.

### `trial`

Trial available.  

**Blank:** False

**Format:** TRUE/FALSE

