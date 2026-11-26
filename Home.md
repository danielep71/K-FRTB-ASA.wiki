<div align="center">

# 📈 K-FRTB-ASA Wiki

**FRTB standardized approach for market risk in Excel VBA**

[![Framework](https://img.shields.io/badge/Framework-Basel_MAR20--MAR23-1f3a5f?style=flat-square)](Regulatory-Basis)
[![Status](https://img.shields.io/badge/Status-Prototype_0.2.0-D93F0B?style=flat-square)](Open-Items-and-Limitations)
[![Reconciliation](https://img.shields.io/badge/Reconciliation-LibreOffice_vs_reference-2ea44f?style=flat-square)](Validation-Approach)
[![Regression](https://img.shields.io/badge/Regression-52_items-2ea44f?style=flat-square)](Test-Catalogue)
[![Excel evidence](https://img.shields.io/badge/Excel_evidence-partial-217346?style=flat-square)](Validation-Approach#-what-is-not-validated)
[![License](https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square)](https://github.com/danielep71/K-FRTB-ASA/blob/main/LICENSE)

</div>

> 📌 **Guide, not policy.** The versioned documents in the
> [repository](https://github.com/danielep71/K-FRTB-ASA) govern: the
> [README](https://github.com/danielep71/K-FRTB-ASA/blob/main/README.md), the
> [methodology](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md),
> the [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md)
> and the [validation record](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/validation.md).
> Where a wiki page differs from them, the repository wins.

K-FRTB-ASA calculates the **standardized approach capital requirement for
market risk** of the Basel Framework. It covers the sensitivities-based method
(SBM, MAR21), the default risk capital requirement for non-securitizations
(DRC, MAR22) and the residual risk add-on (RRAO, MAR23). You enter
sensitivities and positions; the workbook nets them per risk factor, applies
the risk weights and correlations of each bucket, aggregates under three
correlation scenarios and writes every intermediate result. A bank's own
figure can then be checked step by step.

It is a workbook with reviewable VBA source: no add-in, no DLL, no installer,
no extra VBA reference and no real portfolio data in the repository. The
macro-enabled workbook is not stored in the repository; it is built from a
macro-free template and the exported modules.

**Status: prototype 0.2.0.** The VBA runs headless in LibreOffice and
reproduces every output of an independent Python reference. It does so on a
synthetic sample portfolio and on a variant with all discretions and invalid
rows. The first desktop Excel run, on October 31, 2026, covers candidate
`323260bb38116cd64c616e7acd73af7d8bdc9482` on `release/v0.3.0`: builds,
compiles, 52 regression items and both round trips passed on one Windows
host, as recorded in the [Excel record](https://github.com/danielep71/K-FRTB-ASA/blob/4a3b97412e7a3b7f4c80b736d239a88377f851d5/docs/evidence/2026-10-31-excel-run-323260b.md).
A later full run of the unattended check, on November 26, 2026 on `6777292`,
passed all 28 checks
([record](https://github.com/danielep71/K-FRTB-ASA/blob/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/evidence/2026-11-26-excel-check-6777292.md)).
Further manual checks remain
under #28, #72, #85 and #206. No result is validated for regulatory use. See
[Open Items and Limitations](Open-Items-and-Limitations).

```text
K_FRTB-SA = K_SBM + K_DRC + K_RRAO                                   (MAR20.4)
K_SBM     = max over {low, medium, high} correlation scenarios of
            sum over risk classes of (delta + vega + curvature)      (MAR21.7)
RWA       = 12.5 x K_FRTB-SA                                         (MAR20.1)
```

---

## ⚖️ Regulation

What the FRTB standardized approach requires, as K-FRTB-ASA implements it,
with the MAR paragraph references.

| Page | What it covers |
| --- | --- |
| 📐 [FRTB-SA Overview](FRTB-SA-Overview) | Where the standardized approach sits in the market risk and CVA frameworks, its three components and the capital formula |
| 📚 [Regulatory Sources](Regulatory-Sources) | The Basel chapters the methodology was checked against, their versions and check dates, and the EU research reference |
| 🧭 [Regulatory Basis](Regulatory-Basis) | The Basel baseline, the implemented scope, the discretions and what the evidence does and does not establish |
| 🧮 [Sensitivities-Based Method](Sensitivities-Based-Method) | Risk factors, sensitivities, delta, vega and curvature aggregation, the three correlation scenarios |
| 📊 [Risk Classes and Parameters](Risk-Classes-and-Parameters) | Buckets, risk weights and correlations of GIRR, CSR non-securitization, equity, commodity and FX |
| 💳 [Default Risk Charge](Default-Risk-Charge) | Jump-to-default, maturity scaling, seniority netting, hedge benefit ratio and bucket aggregation |
| 🧩 [Residual Risk Add-On](Residual-Risk-Add-On) | Exotic and other residual risks |
| 🧪 [Worked Examples](Worked-Examples) | Hand calculations on the sample portfolio: FX delta, an equity bucket, DRC, RRAO and the totals |

## 🧮 Repository and workbook

How to build, run and check the workbook, and how the repository is organized.

| Page | What it covers |
| --- | --- |
| 🚀 [Getting Started](Getting-Started) | Clone, checks, building the workbook in Excel, the first run, updating the VBA |
| 🗺️ [Workbook Guide](Workbook-Guide) | The 23 sheets, their roles, the navigation bar, the protection, buttons and conventions |
| 📥 [Inputs](Inputs) | Control settings, the five input sheets column by column, the parameter sheets and the input rules |
| 📤 [Outputs and Log](Outputs-and-Log) | Results, Out_Summary, Out_RiskClass, Out_Buckets, Out_DRC and the Log messages |
| ⚙️ [How It Works](How-It-Works) | The run flow, the modules, the template and the source of truth |
| 🧪 [Test Catalogue](Test-Catalogue) | The automated checks, the hand-calculated tests and the 52-item regression |
| ✅ [Validation Approach](Validation-Approach) | Evidence classes, what is validated, what is not, and the Excel evidence record |
| 🛠️ [Troubleshooting](Troubleshooting) | Log messages, runs that stop, macros and build problems |
| 🚧 [Open Items and Limitations](Open-Items-and-Limitations) | Prototype limits, the interpretation decisions and the roadmap |

---

## 🔗 Repository

| Document | Purpose |
| --- | --- |
| [README](https://github.com/danielep71/K-FRTB-ASA/blob/main/README.md) | Overview, status, quick start, workbook and validation summary |
| [Methodology](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md) | Formulas, parameters, BIS check and interpretation decisions |
| [Workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md) | Source of truth, build, update, sheets, running and the round trip |
| [Validation](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/validation.md) | Automated checks and what is not validated |
| [Excel evidence](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/EXCEL_EVIDENCE.md) | The Excel evidence record and its validator |
| [Scope](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/SCOPE.md) | Functional scope, platform decisions and the source and validation policy |
| [Roadmap](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/ROADMAP.md) | Milestone plan up to the first certified release |
| [Market risk diagrams](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/assets/market-risk/README.md) | The five method maps used on these pages |
| [Governance](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/GOVERNANCE.md) · [Releasing](https://github.com/danielep71/K-FRTB-ASA/blob/main/RELEASING.md) · [Contributing](https://github.com/danielep71/K-FRTB-ASA/blob/main/CONTRIBUTING.md) | Branches, issues, releases and contributions |
| [CHANGELOG](https://github.com/danielep71/K-FRTB-ASA/blob/main/CHANGELOG.md) | Recorded changes |
| [Issues](https://github.com/danielep71/K-FRTB-ASA/issues) · [Milestones](https://github.com/danielep71/K-FRTB-ASA/milestones) | Open work and progress |
| [Security policy](https://github.com/danielep71/K-FRTB-ASA/blob/main/SECURITY.md) | Private vulnerability reporting |

Questions and proposals go to the
[issues](https://github.com/danielep71/K-FRTB-ASA/issues). Keep every example
synthetic: never post client, counterparty or position data.
