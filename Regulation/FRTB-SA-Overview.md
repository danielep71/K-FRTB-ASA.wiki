# 📐 FRTB-SA Overview

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Framework](https://img.shields.io/badge/Framework-Basel_MAR20--MAR23-1f3a5f?style=flat-square)](Regulatory-Sources)
[![Scope](https://img.shields.io/badge/Scope-SBM_%C2%B7_DRC_non--sec_%C2%B7_RRAO-0969da?style=flat-square)](Regulatory-Basis)
[![Status](https://img.shields.io/badge/Status-Prototype_0.2.0-D93F0B?style=flat-square)](Open-Items-and-Limitations)

</p>

> 📌 **Guide, not policy.** [docs/methodology.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md) governs; where this page differs, the repository wins.

This page explains what the standardized approach of the Fundamental Review
of the Trading Book (FRTB-SA) measures, where it sits among the capital
requirements for market and CVA risk, and how its three components combine.
The formulas are on the pages linked below; the sources and their versions
are on [Regulatory Sources](Regulatory-Sources).

**Status at prototype 0.2.0:** SBM for five risk classes, DRC for
non-securitizations and RRAO are implemented. The [Excel record](https://github.com/danielep71/K-FRTB-ASA/blob/4a3b97412e7a3b7f4c80b736d239a88377f851d5/docs/evidence/2026-10-31-excel-run-323260b.md)
records the first desktop Excel run on candidate `323260b`, not every
subsequent commit or host. See [Regulatory Basis](Regulatory-Basis).

---

## 🧭 What FRTB-SA is

FRTB-SA is the standardized, non-modeled method of the Basel Framework for the
**own funds requirement for market risk**. It needs no internal risk model:
the bank supplies sensitivities to prescribed risk factors and default and
residual-risk positions, and the regulation prints the risk weights,
correlations and aggregation rules.

| Chapter | Content | Role in K-FRTB-ASA |
| --- | --- | --- |
| **MAR20** | Structure of the standardized approach: the three components, monthly calculation and reporting, the 12.5 conversion to RWA, the correlation trading portfolio | Total = SBM + DRC + RRAO |
| **MAR21** | Sensitivities-based method: risk factors, sensitivities, risk weights, correlations, delta, vega and curvature aggregation | Implemented for GIRR, CSR non-securitization, equity, commodity and FX |
| **MAR22** | Default risk capital requirement | Implemented for non-securitizations |
| **MAR23** | Residual risk add-on | Implemented; eligibility is an input |

The chapters have been in force since 1 January 2023 in the Basel Framework.
Jurisdictions implement them through their own rules and dates; K-FRTB-ASA
follows the Basel text and has no jurisdiction profile (see
[Regulatory Basis](Regulatory-Basis)).

### 📋 Perimeter and choice of approach

Market risk capital covers trading book positions and the FX and commodity
risk of the banking book; the boundary between the two books is set by
chapter RBC25. Within that perimeter a bank may use three methods:

| Method | Chapters | K-FRTB-ASA |
| --- | --- | --- |
| Standardized approach | MAR20–MAR23 | Implemented in part (see [Regulatory Basis](Regulatory-Basis)) |
| Internal models approach (IMA), desk by desk | MAR30–MAR33 | Not implemented |
| Simplified standardized approach, for eligible banks | MAR40 | Not implemented |

Banks calculate the standardized approach monthly and report it to the
supervisor (MAR20.2). Securitization positions are out of the IMA scope and
use the standardized approach (MAR30.4).

---

## 🕸️ Where FRTB-SA fits

Market risk and CVA risk are **two separate capital requirements**. Each has
its own approaches, and neither includes the other. The framework diagram
maps both, with the earlier Basel rules each approach replaced:

![Market risk and CVA risk as two separate capital requirements: market risk uses the internal models approach for approved desks (expected shortfall, non-modellable risk factors, default risk charge) and the standardized approach for other desks (sensitivities-based method, default risk charge, residual risk add-on); CVA risk uses BA-CVA, reduced or full, SA-CVA, delta and vega, or the MAR50.9 alternative; below each approach the earlier Basel rule; each requirement converts to risk-weighted assets at 12.5 times capital](https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/main/docs/assets/market-risk/Market_risk_framework.png)

| Band | Approaches | Earlier rule below each approach |
| --- | --- | --- |
| Market risk | IMA for approved desks: expected shortfall, non-modellable risk factors (stressed expected shortfall), default risk charge. SA for the other desks: SBM, DRC, RRAO | Basel 2.5 (2009): VaR and stressed VaR, risks not in VaR in some jurisdictions, incremental risk charge, standardized measurement method, no Pillar 1 charge for residual risks |
| CVA risk | BA-CVA, reduced or full; SA-CVA, delta and vega, with supervisory approval; the MAR50.9 alternative (100% of CCR capital) | Basel III (2011): standardized and advanced CVA charges |
| Total | RWA = 12.5 × K<sub>market</sub> + 12.5 × K<sub>CVA</sub> | |

The diagram is a method map: it does not describe what K-FRTB-ASA implements.
The earlier rules are drawn approach by approach as a simplification; the old
and new charges are not equivalent. The CVA method names of Basel III (2011)
were not re-read in the primary text ([Regulatory Sources](Regulatory-Sources)).

### 🔁 Inside the standardized approach

The standardized approach starts from risk measures produced upstream by the
bank's valuation systems. K-FRTB-ASA performs the regulatory aggregation; it
does not price instruments.

![Where FRTB-SA fits: the regulatory perimeter and supplied risk inputs feed the standardized approach, which applies the sensitivities-based method and the complementary charges and produces capital and RWA](https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/main/docs/assets/market-risk/FRTB_uses.png)

---

## 🧮 The capital formula

The standardized approach capital requirement is the simple sum of three
components (MAR20.4):

```text
K_FRTB-SA = K_SBM + K_DRC + K_RRAO
RWA       = 12.5 x K_FRTB-SA                                         (MAR20.1)
```

![FRTB-SA aggregation: SBM, DRC and RRAO branches from inputs to their capital, added into the standardized capital requirement and converted to RWA at 12.5 times capital](https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/main/docs/assets/market-risk/FRTB_aggregation.png)

| Component | What it captures | How it aggregates | Page |
| --- | --- | --- | --- |
| **SBM** | Delta, vega and curvature risk of prescribed risk factors in seven risk classes | Within buckets, across buckets, then across risk classes, under three correlation scenarios; the largest scenario total binds (MAR21.6–21.7) | [Sensitivities-Based Method](Sensitivities-Based-Method) |
| **DRC** | Jump-to-default risk | Gross JTD, maturity scaling, netting per obligor, hedge benefit ratio per bucket, simple sum of buckets (MAR22) | [Default Risk Charge](Default-Risk-Charge) |
| **RRAO** | Risks the SBM does not capture: exotic underlyings and other residual risks | Gross notional times a risk weight, simple sum, no offset (MAR23) | [Residual Risk Add-On](Residual-Risk-Add-On) |

### 🎚️ Risk classes

MAR21 has seven risk classes. K-FRTB-ASA implements five and rejects the other
two:

| Risk class | Code | K-FRTB-ASA |
| --- | --- | --- |
| General interest rate risk | `GIRR` | Implemented |
| Credit spread risk, non-securitization | `CSR_NS` | Implemented |
| Credit spread risk, securitization (non-correlation trading portfolio) | — | Not implemented; rows rejected |
| Credit spread risk, securitization (correlation trading portfolio) | — | Not implemented; rows rejected |
| Equity risk | `EQ` | Implemented |
| Commodity risk | `COM` | Implemented |
| Foreign exchange risk | `FX` | Implemented |

A row of an unsupported risk class is rejected and listed on the `Log` sheet;
a missing component is never silently counted as zero.

---

## 🗂️ Reference card

| Item | Value | Reference |
| --- | --- | --- |
| Correlation scenarios | High `min(1.25 ρ, 1)`, medium `ρ`, low `max(2ρ − 1, 0.75ρ)` | MAR21.6 |
| Binding scenario | Largest SBM total over the three scenarios | MAR21.7 |
| Vega risk weight | `min(55% × sqrt(LH / 10), 100%)` | MAR21.92 |
| Curvature correlations | Delta correlations squared | MAR21.100–21.101 |
| DRC risk weights | AAA 0.5% … CCC 50%, unrated 15%, defaulted 100% | MAR22.24 |
| DRC maturity scaling | `min(max(M, 0.25), 1)` | MAR22.15–22.18 |
| RRAO risk weights | Exotic 1.0%, other 0.1% | MAR23.8 |
| RWA conversion | 12.5 × capital | MAR20.1 |

---

## 🧭 Where to go next

| If you want to | Read |
| --- | --- |
| Know which Basel chapters, in which versions, the methodology was checked against | [Regulatory Sources](Regulatory-Sources) |
| Know the baseline, the implemented scope and the discretions | [Regulatory Basis](Regulatory-Basis) |
| Follow delta, vega and curvature aggregation | [Sensitivities-Based Method](Sensitivities-Based-Method) |
| Look up a risk weight or a correlation | [Risk Classes and Parameters](Risk-Classes-and-Parameters) |
| Follow the default risk charge | [Default Risk Charge](Default-Risk-Charge) |
| Reproduce numbers by hand | [Worked Examples](Worked-Examples) |
| Build and run the workbook | [Getting Started](Getting-Started) |

---

## 🔗 Related

- [Regulatory Sources](Regulatory-Sources) · [Regulatory Basis](Regulatory-Basis) · [Worked Examples](Worked-Examples) · [Home](Home)
- Official texts: [MAR20](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/20/inforce/2023-01-01/published/2020-03-27) · [MAR21](https://www.bis.org/basel_framework/chapter/MAR/21.htm?inforce=20230101&published=20200327) · [MAR22](https://www.bis.org/basel_framework/chapter/MAR/22.htm?inforce=20230101&published=20200327) · [MAR23](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/23/inforce/2023-01-01/published/2020-03-27)
- Repository: [methodology](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md) · [market risk diagrams](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/assets/market-risk/README.md)
