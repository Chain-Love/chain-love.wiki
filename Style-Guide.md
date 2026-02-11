These rules apply across all categories and columns. Avoid repeating them inside individual column definitions.

## General Recommendations

* General consideration when filling the columns for the entity should be "would it be useful for me as a developer to know about this particular feature?".
* Reuse as much as possible. Check previous records to ensure consistency in the entry naming. For example, if in the file we have "IP protection" as one of the security features - keep it named the same across the entire database.
* Use the "providers" folder for [references](Provider-References). If your provider exist on multiple networks - add it to the "providers" folder to be reused in the "networks" folder. If your provider exists on all networks (chain-agnostic) - add it to the `offchain` folder.
* For adding new columns and providers category please create an issue in the repository.
* For most columns the Markdown is supported - can be useful when it is necessary to provide specific links in the text.
* Avoid duplicating information in the columns as much as possible.
* A-z sorting in every document is mandatory

## Booleans

* Always use uppercase `TRUE`/`FALSE`.

## JSON columns

* Always validate JSON with [jsonformatter.org](https://jsonformatter.org/).

## Common abbreviations

* **"TBD"** can be used only by the internal Chain.Love's team and is added when major changes happens in DB (for example - adding a number of new columns with values that are not yet defined in the DB). It exists to ensure external contributors does not remain blocked by the changes provided by the Chain.Love's team.