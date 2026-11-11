# 📚 Regulatory Sources

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Sources](https://img.shields.io/badge/Sources-MAR20--MAR23_%C2%B7_MAR30--MAR50-1f3a5f?style=flat-square)](#-source-list)
[![BIS check](https://img.shields.io/badge/BIS_check-2026--10--17-2ea44f?style=flat-square)](#-the-bis-check)
[![Copies](https://img.shields.io/badge/Stored_copies-none-6E7781?style=flat-square)](#-what-is-not-recorded)

</p>

> 📌 **Guide, not policy.** The [BIS check](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#bis-check) of the methodology and the [source and validation policy](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/SCOPE.md#source-and-validation-policy) govern; where this page differs, the repository wins.

K-FRTB-ASA cites its rules from the chapters of the Basel Framework. This page
lists those chapters, what each is relied on for, in which version it was
read and when, and what has deliberately not been checked.

A source list records what the methodology was checked against. It is not a
legal opinion, and citing a paragraph does not validate the numbers the
engine produces from it; that is the job of the tests (see
[Validation Approach](Validation-Approach)).

### ⚖️ Legal status

- **Basel Framework and BCBS publications:** international prudential
  standards. They apply to banks only through the rules of a jurisdiction,
  which may differ in content and in dates.
- **EU CRR:** binding EU legislation. The authentic acts are those published
  in the Official Journal; a consolidated EUR-Lex text is a reference tool
  with no legal effect of its own. K-FRTB-ASA has **no EU profile**: the CRR
  is listed as a research reference only.

---

## 📚 Source list

### Implemented rules

| Chapter | Title | Relied on for | Version read | Checked |
| --- | --- | --- | --- | --- |
| [MAR20](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/20/inforce/2023-01-01/published/2020-03-27) | Standardised approach: general provisions and structure | The three components (MAR20.4), RWA = 12.5 × capital (MAR20.1), monthly calculation (MAR20.2) | In force 1 January 2023, published 27 March 2020 | 2026-10-27 (diagrams, #98) |
| [MAR21](https://www.bis.org/basel_framework/chapter/MAR/21.htm?inforce=20230101&published=20200327) | Standardised approach: sensitivities-based method | Risk factors, sensitivities, risk weights, correlations, scenarios, delta, vega and curvature aggregation | In force 1 January 2023; republished 23 March 2026 with FAQ changes only | 2026-10-17 (every parameter and rule) |
| [MAR22](https://www.bis.org/basel_framework/chapter/MAR/22.htm?inforce=20230101&published=20200327) | Standardised approach: default risk capital requirement | Non-securitization JTD, LGD, maturity scaling, netting, buckets, risk weights, hedge benefit ratio | In force 1 January 2023, as of 27 March 2020 | 2026-10-17 |
| [MAR23](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/23/inforce/2023-01-01/published/2020-03-27) | Standardised approach: residual risk add-on | Exotic and other residual risk weights (MAR23.8) | In force 1 January 2023, as of 27 March 2020 | 2026-10-17 |

### Context only (diagrams)

These chapters are cited by the [market risk diagrams](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/assets/market-risk/README.md)
to place FRTB-SA among the other approaches. Nothing in the engine depends
on them.

| Source | Cited for | Checked |
| --- | --- | --- |
| [MAR30](https://www.bis.org/basel_framework/chapter/MAR/30.htm?inforce=20230101&published=20200327), [MAR33](https://www.bis.org/basel_framework/chapter/MAR/33.htm?inforce=20230101&published=20200327) | Internal models approach: securitizations out of IMA scope (MAR30.4), the IMA components and the aggregate requirement (MAR33) | 2026-10-27 (#102) |
| MAR40 | Simplified standardized approach, named but not drawn | Named only |
| [MAR50](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/50/inforce/2023-01-01/published/2020-07-08) | CVA risk: BA-CVA, SA-CVA, MAR50.7–50.9, delta and vega of SA-CVA, RWA | 2026-10-27 (#98, #102) |
| RBC25 | Boundary between the banking book and the trading book | 2026-10-27 (title and scope) |
| [BCBS 158](https://www.bis.org/publ/bcbs158.htm) (2009) | Basel 2.5: stressed VaR, incremental risk charge for default and migration | 2026-10-27, landing page (#102) |
| [BCBS 189](https://www.bis.org/publ/bcbs189.htm) (2011) | Basel III: the earlier standardized and advanced CVA charges | **Method names not re-read in the primary text** (#102) |
| [Bundesbank, CVA risk](https://www.bundesbank.de/en/tasks/financial-supervision/individual-aspects/own-funds-requirements/cva-risk-743524) | Context for the CVA diagrams | 2026-10-27 |

### Research reference

| Source | Status |
| --- | --- |
| [Consolidated CRR, 1 January 2026](https://eur-lex.europa.eu/eli/reg/2013/575/2026-01-01/eng) | Initial EU research reference, checked 2026-10-17. Not a selected implementation baseline, and not a statement that all provisions apply on the same date. An EU profile would need the Official Journal acts, the delegated and implementing acts and the applicable transition dates |

---

## ✅ The BIS check

On 2026-10-17 every parameter and rule of the
[methodology](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md)
was compared with the BIS Basel Framework pages. The check confirmed the risk
weights, correlations, scenario formulas, curvature rules, DRC and RRAO
parameters, and led to these corrections:

| Item | Correction |
| --- | --- |
| CSR sector table (MAR21.57 Table 5) | Column for bucket 16 added (0% with every bucket); buckets 1–8 vs 17 set to 45% |
| CSR rating factor | 50% only between two buckets of 1–15 with different credit quality; 17 vs 18 is 75% |
| Equity vega liquidity horizon | Index bucket 13 is large cap (20 days), as bucket 12 |
| Vega and curvature correlations | Name only for CSR (no bond/CDS basis), commodity only for commodity (no location) |
| CSR and commodity curvature risk factors | The bond and CDS curves of an issuer, and the delivery locations of a commodity, form one risk factor |
| FX specified pairs | First-order crosses of the specified pairs qualify |

The parameter values the check confirmed are typed a second time,
independently of the workbook code, in
[`tests/regulatory_defaults.py`](https://github.com/danielep71/K-FRTB-ASA/blob/main/tests/regulatory_defaults.py).
A test compares them with the `P_*` sheets of every build (see
[Test Catalogue](Test-Catalogue)).

---

## 🧾 How a rule is recorded

The [source and validation policy](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/SCOPE.md#source-and-validation-policy)
asks, before a rule is implemented, for:

- the issuer, title, direct URL, chapter or article;
- the publication or version date, the effective or application date and the
  retrieval date;
- the profile (Basel or a jurisdiction) and the interpretation assumptions.

Basel and jurisdiction profiles stay explicit; parameters or assumptions from
different versions or regimes are never mixed silently. Every implemented
rule in the methodology and on the `P_*` sheets carries its MAR paragraph.

---

## 🚫 What is not recorded

| Item | State |
| --- | --- |
| Stored copies of the source texts, with hashes | Not kept: the sources are cited by URL and version only |
| A requirement → source → formula → parameter → test matrix | Planned for the regulatory baseline milestone ([roadmap](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/ROADMAP.md)) |
| Published numerical examples | None used: expected values come from an independent reference and hand calculations (see [Validation Approach](Validation-Approach)) |
| National implementations (EU CRR3, other jurisdictions) | Not checked |

---

## 🔗 Related

- [FRTB-SA Overview](FRTB-SA-Overview) · [Regulatory Basis](Regulatory-Basis) · [Validation Approach](Validation-Approach) · [Home](Home)
- Repository: [methodology, BIS check](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#bis-check) · [scope, source policy](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/SCOPE.md#source-and-validation-policy) · [market risk diagrams, sources](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/assets/market-risk/README.md)
