## Database structure

To visualize the entities relation, use the following structure:

`provider -> offer -> listing`

Folder structure:
- `references/providers/providers.csv`: provider identities. Answers the question "what companies provide services in Web3?"
- `references/offers/<category>.csv`: reusable offer templates. Answers the question "What services are being provided by those mentioned in providers?"
- `listings/specific-networks/<network>/<category>.csv`: network-specific listings. Answers the question "On which networks may I get these services?"
- `listings/all-networks/<category>.csv`: listings propagated to every network output under the [placement policy](#global-and-network-specific-placement) below.

`<category>` is one of many categories in Chain.Love database. Check [Chain.Love website](https://chain.love) to learn about data we provide and read about [categories definitions](https://github.com/Chain-Love/chain-love/wiki/Categories-definitions). New categories may be added via [a DBIP issue](https://github.com/Chain-Love/chain-love/issues/new?template=db_improvement_proposal.yml).

## Global and network-specific placement

The [maintainer decision on DBIP #4065](https://github.com/Chain-Love/chain-love/issues/4065#issuecomment-7284360237) defines the placement policy:

| Offer | Listing placement | Evidence |
| --- | --- | --- |
| Genuinely chain-agnostic product or service | `listings/all-networks/<category>.csv` | Verify that the offer exists and is independent of the target network. |
| General Enterprise custom-service proposal | `listings/all-networks/<category>.csv` | Verify the provider's Enterprise offering. Explicit documentation of every network is not required for global placement. |
| Network-limited non-Enterprise product or plan | `listings/specific-networks/<network>/<category>.csv` | Verify each exact network/chain pair using first-party provider sources. |

Keep canonical offers in `references/offers/<category>.csv`, even when they exist on only one network. Listings reference them through `!offer:<slug>` and override verified network-specific properties where needed.

### Evidence and technical capabilities

A general Enterprise proposal represents an individual service to discuss with the provider. Its global placement does not establish an existing native endpoint, archive coverage, method allowlist, throughput, price or SLA on every network. It does not imply identical technical capabilities across networks. The exception applies to placement of the general proposal; claims about a specific product or deployment still need supporting evidence.

Verify every added link and keep technical claims source-backed under either placement policy. For network-limited non-Enterprise offers, EVM compatibility, an existing database row or a generic sales page is insufficient evidence of a documented deployment. Leave unverified pairs unlisted. Do not relabel an EVM API as a native API for another network merely because the offer is global.

### Consolidating general proposals

Use one global listing per general Enterprise product/plan. Do not retain network-specific copies of that same proposal after moving it to `all-networks`. Distinct products or commercial terms must not be collapsed merely because they share a provider or `planType`.

Compare the canonical terms before merging offer records, including prices, limits, security terms and SLAs; history suffixes alone do not establish equivalence. Review any retired identifiers and removed listing overrides explicitly. Do not silently discard differing terms or copy network-specific claims into a global offer.

Applicability checks must follow this placement policy and preserve the general Enterprise exception. A global proposal is not evidence that every provider already operates the service on every network to which the converter expands it.

## General rules

- **Only actively maintained providers and offers are accepted.**
- This repo is somewhat complicated. There is [a wizard](https://app.chain.love/contributor) that will simplify a contribution process for you tenfold. Use it as a starting point.
- Add only data you are 100% sure about. If uncertain, leave blank or skip until verified.
- Keep data useful for developers and researchers. Do not add decorative or redundant text.
- Reuse existing wording where possible (for example security feature names) to keep filtering consistent.
- Keep provider identity and offer identity separated:
  - `provider` = who provides the service.
  - `offer` = what specific product/plan/tool is being listed.
- In `listings`, always use `!offer:<slug>` in `offer` column. _Historically, there may be some entries that exist without a reference in `offers`, but all new offers should only mention `offers` and provide override for any columns necessary._
- Avoid duplicating information across columns.
- Avoid adding tools that are in deprecated, archived state or have not been updated for over a year.
- Keep each CSV A-Z sorted by `slug`.
- For adding new columns or new categories, open [a DBIP issue](https://github.com/Chain-Love/chain-love/issues/new?template=db_improvement_proposal.yml) first.
- Verify every added link, applicability and technical claims according to the [placement policy](#global-and-network-specific-placement), including its general Enterprise exception.
- For most columns, Markdown is supported when you need emphasis or inline links in free-text fields (follow each category page for which columns apply).

## Link formatting

The link formatting is a bit tricky for now, as the offers are having support for custom buttons names, while providers are having a predefined set of buttons. 

- In `references/providers/providers.csv`:
  - `website`, `docs` -> full URLs.
  - `logoPath` -> image filename only (for example `alchemy.png`). Consumers prepend `references/providers/images/` when building URLs.
  - `x`, `github`, `discord`, `telegram`, `linkedin` -> value after domain only.
    - Example: `https://github.com/Chain-Love/chain-love` -> `Chain-Love/chain-love`.
- In offer/listing CSVs (`actionButtons` column), use Markdown links:
  - `[Website](https://example.com)`
  - `[Docs](https://example.com/docs)`

## Booleans

- Always use uppercase `TRUE`/`FALSE`.

## JSON columns

- Always validate JSON with [jsonformatter.org](https://jsonformatter.org/).
- For SDK `dependencies`, follow the [SDK-specific definition](SDKs#dependencies): only verified, direct package/module prerequisites users must install or supply separately, with identifiers only and no versions. Do not copy full manifests. Canonical blank means unverified; `[]` means verified none; a blank referenced listing inherits its canonical value.

## Common abbreviations

- `TBD` can be used only by the internal Chain.Love team for transitional schema rollouts.
