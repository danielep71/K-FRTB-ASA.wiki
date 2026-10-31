# 🧭 Regulatory Basis

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Baseline](https://img.shields.io/badge/Baseline-Basel_MAR21--MAR23-1f3a5f?style=flat-square)](Regulatory-Sources)
[![Profile](https://img.shields.io/badge/Jurisdiction_profile-none-6E7781?style=flat-square)](#-baseline-and-profile)
[![Validated](https://img.shields.io/badge/Regulatory_use-not_validated-B60205?style=flat-square)](#-what-the-evidence-establishes)

</p>

> 📌 **Guide, not policy.** [docs/SCOPE.md](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/SCOPE.md) and the [methodology](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/methodology.md) govern; where this page differs, the repository wins.

This page states which regulation K-FRTB-SA follows, what part of it the
prototype implements, which choices a user can make, and what the existing
evidence does and does not establish.

---

## 🧭 Baseline and profile

| Question | Answer |
| --- | --- |
| Regulatory baseline | Basel Framework MAR21–MAR23, in force since 1 January 2023 |
| Jurisdiction profile | None selected. No EU CRR3 or other national variant is implemented |
| Parameters | Editable defaults on the `P_*` sheets, each with its MAR paragraph, checked against the BIS text on 2026-10-17 |
| Reporting currency | Set on `Control` (`REPORTING_CCY`, default `EUR`); every input amount is in it |
| Purpose | Evaluation, benchmarking, model challenge and education. No regulatory reporting or production capital determination |

> [!IMPORTANT]
> Verify every parameter against the regulation that applies to you (Basel,
> CRR3 or another jurisdiction) before relying on any figure.

---

## 📦 Implemented scope

| Component | Implemented | Not implemented |
| --- | --- | --- |
| SBM risk classes | GIRR, CSR non-securitization, equity, commodity, FX | CSR securitization (non-CTP), CSR securitization (CTP) |
| SBM measures | Delta, vega, curvature; netting per risk factor; other-sector buckets without diversification; the alternative `Sb` | Computing sensitivities and CVRs from pricing models |
| Correlation scenarios | Low, medium, high for every `ρ` and `γ` (squared for curvature); SBM = max of the three totals | Standalone trading desks assessed separately |
| DRC | Non-securitizations: JTD, LGD by seniority or override, maturity scaling, seniority netting, hedge benefit ratio per bucket | Securitizations (non-CTP), correlation trading portfolio |
| RRAO | Exotic (1.0%) and other (0.1%) residual risks | Automatic identification of RRAO instruments |

Rows for an unsupported risk class are **rejected and logged**, so a missing
component is never silently counted as zero.

### 🧱 Boundaries of the inputs

- **Sensitivities and CVRs are inputs.** They must follow MAR21.19–MAR21.26;
  the workbook does not price instruments (see
  [Sensitivities-Based Method](Sensitivities-Based-Method#-sensitivities)).
- **The perimeter is the user's.** The trading book boundary (RBC25) and the
  allocation of FX and commodity banking book positions happen before the
  inputs.
- **RRAO eligibility is an input.** The user classifies an instrument as
  `EXOTIC` or `OTHER`; the workbook applies the weight.

---

<a id="-discretions"></a>

## 🎛️ Discretions

Four settings on `Control` switch national or bank discretions on. All are
`FALSE` by default.

| Setting | Effect | Reference |
| --- | --- | --- |
| `GIRR_SPECIFIED_CCY_DISCRETION` | GIRR delta risk weights (tenor, inflation and cross-currency basis) divided by √2 for EUR, USD, GBP, AUD, JPY, SEK, CAD and the reporting currency | MAR21.44 |
| `FX_SPECIFIED_PAIR_DISCRETION` | FX risk weight divided by √2 for the specified currency pairs and their first-order crosses | MAR21.88 |
| `FX_CURVATURE_DIVISOR` | FX CVRs of options that do not reference the reporting currency divided by 1.5 | MAR21.98 |
| `FX_CURVATURE_DIVISOR_ALL` | All FX CVRs divided by 1.5 | MAR21.98 |

`FX_CURVATURE_DIVISOR` relies on the `RefReportingCcy` flag of `In_Curvature`.
`FX_CURVATURE_DIVISOR_ALL` is the MAR21.98 alternative that needs
supervisory approval and curvature sensitivities for all currencies: switch
it on only if that approval applies.

---

<a id="-interpretations-still-open"></a>

## 🔎 Interpretations decided

The owner decided the six readings of the methodology on October 27, 2026
(#29). Each is implemented with tests on the milestone 3 branch:

| # | Topic | Decision | Issue |
| --- | --- | --- | --- |
| 1 | Scope of the GIRR √2 discretion | The literal reading of MAR21.44: the tenor, inflation and cross-currency basis weights are all divided | #136 |
| 2 | Covered bonds | The 1.5% risk weight for covered bonds rated AA- or better (MAR21.53 fn 17, bank's discretion) is not modeled: bucket 8 uses 2.5%. A `P_CSR` override applies to the whole bucket, so it suits only a book rated AA- or better throughout | #140 |
| 3 | FX curvature divisor | Options not referencing the reporting currency, flagged per row; all FX instruments only with `FX_CURVATURE_DIVISOR_ALL` (see above) | #144 |
| 4 | DRC obligor attributes | An obligor split across buckets is rejected; differing credit qualities take the worst, with a warning. A blank maturity is one year; cash equity takes 0.25 or at least 1 | #142, #134 |
| 5 | Ties between scenarios | Resolved in the order low, medium, high, as a reporting convention; `Results` notes a tie | #138 |
| 6 | Curvature risk weights | Not used: CVRs are bank inputs under a documented shock contract; the workbook takes no position on √2 for curvature shocks | #140 |

---

## 🧪 What the evidence establishes

The [validation record](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/validation.md)
separates four kinds of evidence. They establish different things:

| Kind | What exists | What it shows | What it does not show |
| --- | --- | --- | --- |
| Static checks | VBA lint, template freshness, parameter spot check | The source is well formed; the parameters equal an independently typed list of the BIS values | That the code runs in Excel |
| Runtime execution | Headless LibreOffice runs of the VBA | The VBA executes and logs invalid rows | Excel behavior: LibreOffice's VBA support is not Excel's |
| Independent numerical comparison | A Python reference written separately from the VBA; hand-calculated cases | Two implementations agree on every output | That their shared reading of MAR21–MAR23 is right |
| Methodology review | The BIS check of 2026-10-17 | The parameters and rules match the BIS text as transcribed | Independent review of the interpretation decisions (#29); independent validation |

**No result is validated for regulatory use.** The reference and the VBA
share the same reading of the regulation, so their agreement does not prove
that reading is correct. Excel compilation and runtime evidence is pending
(#28). See [Validation Approach](Validation-Approach).

---

## 🗺️ Where the scope goes next

The [roadmap](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/ROADMAP.md)
sets the path from this prototype to a first certified release. The next
milestone fixes exactly what will be certified: the standard and its version,
any CRR profile, the included products, the exclusions and the
interpretations above. It also records the meaning of certification, the
validator's role, the target platform and the supported Excel environments.

---

## 🔗 Related

- [FRTB-SA Overview](FRTB-SA-Overview) · [Regulatory Sources](Regulatory-Sources) · [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
- Repository: [scope](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/SCOPE.md) · [methodology, interpretations](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/methodology.md#interpretations-and-simplifications-to-review) · [validation](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/validation.md)
