## How to use provider references

In any network CSV (e.g., `networks/<chain>/rpc.csv`, `networks/<chain>/wallet.csv`, etc.), set the provider cell to a reference:

```
!provider:<provider-slug>
```

Example:
```
!provider:quicknode
```
This tells our tools to pull default values from the matching row in `providers/<category>.csv` where `slug == <provider-slug>`. If no provider row exists with that slug, your row is left unchanged, and a worning is printed during PR check.

## How to use offchain folder

Any data you put in the `offchain` folder will automatically be propagated on all the ecosystems and chains in the Chain.Love, which is useful for providers that are either offchains or "chain-insensitive".

## Why this exists

To deduplicate provider data and keep it consistent across networks. You keep reusable facts (e.g., brand name, generic features) in one place (`providers/<category>.csv` or `offchain/<category>.csv`), and inherit them into each network file automatically.

## What gets copied (and when)

Chain.Love resulting database is represented as a set of JSON files that are easily programmatically consumable. Each time a new commit reaches `main` branch, an automatic mechanisms converts all existing CSVs into JSON and places it into `json` branch. Automatic tools that are performing these operations exist in `json-tools` branch. 
When the script processes a network row with `!provider:...`, it merges data from the provider row (same category) into that network row with these rules:

* **Never copied**: slug
* **Always copied**: provider (your `!provider:slug` is replaced with the provider’s human-readable name.)
* **Everything else**:
  * If your network cell is blank, it inherits the provider’s value (if the provider has that column).
  * If your network cell is non-blank, your value wins and is kept "as is".

**Important**: "blank" means an empty string in the CSV. Writing null (the word) is not treated as blank during the copy step, so it will not inherit the provider value. If you want to inherit from the provider, leave the cell empty.

After that script looks into `offchain` folder and automatically copies every entity there into resulting JSON. If there are multiple chains in the resulting file - it will automatically get propagated into each every one of them.