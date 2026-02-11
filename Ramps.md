## Purpose

Lists fiat on/off-ramps (providers that allow users to buy/sell crypto with fiat).

## Storage path

`networks/<network_name>/ramps.csv` - for [references](Provider-References-&-Offchain) and network-focused on/offramps systems
`providers/ramps.csv` - for multi-chain on/offramps systems.
`offchain/ramps.csv` - for chain-agnostic on/offramps systems.

## When to add

* Tool is **directly** useful for building on this chain.
* Docs/install links are public and maintained.

## Example

```csv
slug,provider,actionButtons,kycLevel,paymentMethods,bannedCountries,aggregator,auditsPerformed,deliveryType
banxa,Banxa,"[""[Website](https://banxa.com/)""]",full,"[""credit_card"",""debit_card"",""sepa"",""ach"",""apple_pay"",""google_pay""]","[""AF"",""CU"",""IR"",""KP"",""SY""]",false,"[""ISO27001"",""SOC2_TYPE_II""]",TBD
```

## Columns

### `slug`

Refer to [Common Columns](Common-Columns#slug).

### `provider`

Refer to [Common Columns](Common-Columns#provider).

### `actionButtons`

Refer to [Common Columns](Common-Columns#actionButtons).

### `kycLevel`

How much KYC is required for typical usage.

**Blank**: Yes

**Format**: text

**Examples**: `ID + Face scan`, `Passport`, etc. 

### `paymentMethods`

Supported payment rails/methods.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["credit_card","debit_card","sepa","ach","apple_pay","google_pay","paypal"]`

### `bannedCountries`

Countries where the ramp is not available.

**Blank**: Yes

**Format**: JSON list (2-letter country codes)

**Examples**: `["AF","CU","IR","KP","SY"]`

### `aggregator`

Whether this provider aggregates/white-labels other ramps.

**Blank**: Yes

**Format**: TRUE/FALSE

**Examples**: `TRUE`, `FALSE`

### `auditsPerformed`

Audits, certifications, or compliance attestations.

**Blank**: Yes

**Format**: JSON list

**Examples**: `["PCI_DSS","SOC2_TYPE_II","ISO27001"]`

**Tips**: 

- If possible - set who and when performed the assessment.

### `deliveryType`

How the ramp is integrated/consumed.

**Blank**: Yes

**Format**: text

**Examples**: `Widget`, `API`, `SDK`, etc.

**Tips**:

- Create additional deliveryType beyond one mentioned in examples only if you are absolutely sure that that none of the existing categories fits in, and explain its necessity in your PR.