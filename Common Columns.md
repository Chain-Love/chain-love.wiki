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
