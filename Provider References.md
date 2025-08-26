## How to use provider references

* In any network CSV (e.g., `networks/<chain>/rpc.csv`, `networks/<chain>/wallet.csv`, etc.), set the provider cell to a reference:

```
!provider:<provider-slug>
```

Example:
```
!provider:quicknode
```

This tells our tools to pull default values from the matching row in `providers/<category>.csv` where `slug == <provider-slug>`. If no provider row exists with that slug, your row is left unchanged, and a worning is printed during PR check.

## Why this exists

To deduplicate provider data and keep it consistent across networks. You keep reusable facts (e.g., brand name, generic features) in one place (`providers/<category>.csv`), and inherit them into each network file automatically.

## What gets copied (and when)

When the script processes a network row with `!provider:...`, it merges data from the provider row (same category) into that network row with these rules:

* **Never copied**: slug
* **Always copied**: provider (your !provider:slug is replaced with the provider’s human-readable name/value.)
* **Everything else**:
  * If your network cell is blank, it inherits the provider’s value (if the provider has that column).
  * If your network cell is non-blank, your value wins and is kept "as is".

**Important**: "blank" means an empty string in the CSV. Writing null (the word) is not treated as blank during the copy step, so it will not inherit the provider value. If you want to inherit from the provider, leave the cell empty.
