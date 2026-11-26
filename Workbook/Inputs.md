# 📥 Inputs

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Control](https://img.shields.io/badge/Control-4_settings-217346?style=flat-square)
![Input sheets](https://img.shields.io/badge/Input_sheets-5-0969da?style=flat-square)
![Parameters](https://img.shields.io/badge/P__*_sheets-8-0969da?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [methodology inputs](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#-inputs), the [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md) and the template govern; where this page differs, the repository wins.

The settings on **Control**, the five input sheets column by column, the
parameter sheets and the rules every value must meet. Every amount is in the
**reporting currency**.

---

## 🧭 General input rules

| Rule | What happens |
| --- | --- |
| Where data starts | Every input sheet has its header in row 5 and data from row 6, in columns C onward |
| Where data ends | At the first row whose `ID` and second column are both blank |
| Columns | Read by position. The sheets show readable captions (`Risk class`, `Sub-type`, `Option maturity (years)`, `CVR up`, `Market value`, `Gross notional` …) for the column names below. The headers are not checked: do not insert, delete or move columns |
| Codes | Compared trimmed and in upper case: `girr` reads as `GIRR` |
| Buckets | Numbered risk classes take integers (`8`; `8.6` is rejected, not rounded); GIRR and FX take a three-letter currency code |
| Invalid rows | Skipped and listed on `Log` with the sheet, the row and the reason. A rejected row is never counted as zero |
| Netting | Rows with the same risk factor are netted before weighting (MAR21.4(2)) |
| Row order | Results do not depend on the order of the rows |

### 🔢 Numbers and numeric text

Use actual Excel numeric cells for amounts and parameters. Values entered
with Excel's local decimal separator keep their numeric value. Text cells
follow a locale-independent contract: an optional sign, a decimal point and
an optional `E` exponent (`0.5`, `.5`, `-1.25e2`). The whole trimmed text
must match and fit a VBA Double:

- commas, grouping, currency or type suffixes, embedded spaces, trailing
  characters and overflow are rejected, never partly converted;
- so text `0,5` is rejected on every host, while a numeric cell holding one
  half is accepted on every host.

---

<a id="-control"></a>

## ⚙️ Control

The `[SETTINGS]` table:

| Code | Default | Allowed | Effect | Reference |
| --- | --- | --- | --- | --- |
| `REPORTING_CCY` | `EUR` | A currency code (read as entered, in upper case; not validated) | Currency of every amount; FX sensitivities are against it, and an FX row in this currency is rejected | MAR21.14 |
| `GIRR_SPECIFIED_CCY_DISCRETION` | `FALSE` | `TRUE` / `FALSE` | GIRR delta risk weights (tenor, inflation and cross-currency basis) divided by √2 for the specified currencies and the reporting currency | MAR21.44 |
| `FX_SPECIFIED_PAIR_DISCRETION` | `FALSE` | `TRUE` / `FALSE` | FX risk weight divided by √2 for the specified pairs and their first-order crosses | MAR21.88 |
| `FX_CURVATURE_DIVISOR` | `FALSE` | `TRUE` / `FALSE` | FX CVRs divided by 1.5 for options that do not reference the reporting currency (`RefReportingCcy` not `TRUE` on `In_Curvature`) | MAR21.98 |
| `FX_CURVATURE_DIVISOR_ALL` | `FALSE` | `TRUE` / `FALSE` | All FX CVRs divided by 1.5: the alternative that needs supervisory approval and curvature sensitivities for all currencies, including the reporting currency; it overrides `FX_CURVATURE_DIVISOR` | MAR21.98 |

A missing setting takes its default. The switches read `TRUE`, `YES`, `Y`,
`1` or `-1` as on and `FALSE`, `NO`, `N` or `0` as off; a blank cell or any
other value leaves the default (`FALSE`), **without a warning**: check the
values after editing. The `RefReportingCcy` flag on `In_Curvature` is
stricter (see below). See [Regulatory Basis](Regulatory-Basis#-discretions).

---

## 📈 In_Delta

| Column | Header | Content |
| --- | --- | --- |
| C | `ID` | Your identifier |
| D | `RiskClass` | `GIRR`, `CSR_NS`, `EQ`, `COM`, `FX` |
| E | `Bucket` | GIRR and FX: currency; CSR_NS 1–18; EQ 1–13; COM 1–11 |
| F | `Qualifier` | GIRR: curve name; CSR_NS and EQ: issuer or index; COM: commodity; FX: ignored (the bucket is the currency) |
| G | `SubType` | GIRR: `YIELD` (default), `INFLATION` or `XCCY`; CSR_NS: `BOND` (default) or `CDS`; EQ: `SPOT` (default) or `REPO`; COM: delivery location |
| H | `Tenor` | GIRR yield 0.25–30y; CSR 0.5, 1, 3, 5, 10y; COM 0–30y; blank or ignored for GIRR inflation and cross-currency basis, EQ and FX |
| I | `Sensitivity` | Delta sensitivity as defined in MAR21.19–MAR21.26 |
| J | `Comment` | Free text |

A tenor must be a regulatory vertex of `P_General`; a qualifier is required
except for FX. See [Sensitivities-Based Method](Sensitivities-Based-Method#-risk-factors).

## 📉 In_Vega

| Column | Header | Content |
| --- | --- | --- |
| C | `ID` | Your identifier |
| D | `RiskClass` | As for delta |
| E | `Bucket` | As for delta |
| F | `Qualifier` | CSR_NS and EQ: issuer or index; COM: commodity. Ignored for GIRR (one vega surface per currency) and FX |
| G | `SubType` | Ignored: vega has no bond/CDS basis or delivery location |
| H | `OptionMaturity` | 0.5, 1, 3, 5 or 10 years |
| I | `UnderlyingMaturity` | GIRR only: 0.5, 1, 3, 5 or 10 years |
| J | `Sensitivity` | Vega × implied volatility (MAR21.25) |
| K | `Comment` | Free text |

## 〰️ In_Curvature

| Column | Header | Content |
| --- | --- | --- |
| C | `ID` | Your identifier |
| D | `RiskClass` | As for delta |
| E | `Bucket` | As for delta |
| F | `Qualifier` | CSR_NS and EQ: issuer; COM: commodity. Ignored for GIRR (one risk factor per currency) and FX |
| G | `SubType` | Ignored: bond and CDS curves, and delivery locations, form one risk factor |
| H | `CVR_Up` | CVR for the upward shock, net across instruments; positive for a loss |
| I | `CVR_Down` | CVR for the downward shock, net across instruments; positive for a loss |
| J | `RefReportingCcy` | FX: `TRUE` for options that reference the reporting currency; blank or `FALSE` otherwise, as a Boolean cell or as text in any case. Any other value rejects the row, including `YES`, `NO`, `Y`, `N`, `1` and `0` (#176, on the milestone 3 branch `release/v0.3.0`; main still accepts the aliases until its next integration) |
| K | `Comment` | Free text |

Both CVRs are required, entered before any FX divisor. With
`FX_CURVATURE_DIVISOR`, the FX rows whose `RefReportingCcy` is not `TRUE` are
divided by 1.5 when read; with `FX_CURVATURE_DIVISOR_ALL`, every FX row is.
For FX, use up to two rows per currency, one for each kind of option; they
are netted after the divisor. The shocks the CVRs must follow are in the
[curvature input contract](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#curvature-input-contract-mar215-mar2198-mar2199).

> [!IMPORTANT]
> `RefReportingCcy` moved `Comment` from column J to column K (#144). In a
> workbook built earlier, insert the column or rebuild the workbook:
> otherwise its comments are rejected as invalid flags, unless a comment
> reads exactly `TRUE` or `FALSE`.

## 💳 In_DRC

| Column | Header | Content |
| --- | --- | --- |
| C | `ID` | Your identifier |
| D | `Obligor` | Required; positions with the same obligor are netted |
| E | `Bucket` | `CORP`, `SOV` or `LGM` |
| F | `CreditQuality` | `AAA`, `AA`, `A`, `BBB`, `BB`, `B`, `CCC`, `UNRATED`, `DEFAULTED` |
| G | `Seniority` | `EQUITY`, `NON_SENIOR`, `SENIOR`, `COVERED` |
| H | `Notional` | Signed: negative for a short |
| I | `MarketValue` | Signed: negative for a short |
| J | `Maturity` | Years; blank is one year; floored at 0.25 and capped at 1 in the scaling. `EQUITY` rows: 0.25 or at least 1 only |
| K | `LGD` | Optional override of the seniority LGD |
| L | `Comment` | Free text |

All positions of an obligor must name the same bucket: an obligor split
across buckets is rejected with all its positions. When its credit qualities
differ, the worst one applies, with a warning. See
[Default Risk Charge](Default-Risk-Charge).

## 🧩 In_RRAO

| Column | Header | Content |
| --- | --- | --- |
| C | `ID` | Your identifier |
| D | `Category` | `EXOTIC` or `OTHER` |
| E | `GrossNotional` | Non-negative gross notional |
| F | `Comment` | Free text |

See [Residual Risk Add-On](Residual-Risk-Add-On).

---

## 🧾 Parameter sheets

| Sheet | Tables |
| --- | --- |
| `P_General` | `CORR_SCENARIOS` (high and low multipliers), `VEGA` (`RW_SIGMA`, `ALPHA`), `VEGA_LH` (liquidity horizons), `VERTICES` (GIRR, CSR, commodity tenors; vega maturities) |
| `P_GIRR` | `GIRR_RW` (risk weight by tenor), `GIRR_PARAMS` (correlations, inflation and basis weights, `GAMMA`, `SPECIFIED_DIVISOR`), `GIRR_SPECIFIED_CCY` |
| `P_CSR` | `CSR_BUCKETS` (description, quality, sector group, type, RW), `CSR_PARAMS`, `CSR_GAMMA_SECTOR` |
| `P_EQ` | `EQ_BUCKETS` (spot and repo RW, name correlation), `EQ_PARAMS`, `EQ_GAMMA` |
| `P_COM` | `COM_BUCKETS` (RW, commodity correlation), `COM_PARAMS`, `COM_GAMMA` |
| `P_FX` | `FX_PARAMS` (RW, `GAMMA`, divisors), `FX_SPECIFIED_PAIRS` |
| `P_DRC` | `DRC_RW`, `DRC_SENIORITY` (rank and LGD), `DRC_PARAMS` (maturity floor and cap), `DRC_BUCKETS` |
| `P_RRAO` | `RRAO_RW` |

The values are on [Risk Classes and Parameters](Risk-Classes-and-Parameters).

### Rules for parameter tables

- Each table starts with a `[TAG]` heading, then a header row, then the data
  rows. The engine finds the table by its tag.
- Every numeric value is required: risk weights, correlation matrices,
  liquidity horizons, DRC and RRAO weights, bucket numbers. A blank or
  non-numeric value stops the run.
- Every entry of a `P_General` vertex list is required: an empty list, a
  blank entry (`0.25,,1`) or a trailing comma stops the run.
- A blank key in a populated row, or a completely blank row followed by more
  data before the next tag, stops the run. Blank separator rows between
  tables are fine.
- In a key/value table, a key listed twice keeps its first value; the
  duplicate is a warning, and the repeated key turns red where it is typed or
  pasted (the keys are locked on a protected sheet, so unprotect the sheet
  first).
- The template checks what you type: drop-downs for the switches, the risk
  class, the sub-types and the DRC and RRAO keys, and numbers only in the
  numeric cells. A pasted value bypasses a rule, and the run rejects the same
  rows whatever the rules say ([Workbook Guide](Workbook-Guide#-data-validation-and-repeated-keys)).
- Only the cream cells accept typing on a protected sheet; the headers and the
  `[TAG]` headings are locked ([Protection](Workbook-Guide#-protection)).
- `Log` names the sheet, the table, the data row and the column, or the list.
- `ResetParameters` rewrites every `P_*` sheet with the defaults.

---

## 🔗 Related

- [Workbook Guide](Workbook-Guide) · [Outputs and Log](Outputs-and-Log) · [Troubleshooting](Troubleshooting) · [Home](Home)
- Repository: [methodology, inputs](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#-inputs) · [workbook guide, numeric cells](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#numeric-cells-and-numeric-text) · [`CORE_Params`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/CORE_Params.bas)
