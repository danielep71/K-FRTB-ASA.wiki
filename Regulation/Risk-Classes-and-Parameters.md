# 📊 Risk Classes and Parameters

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Risk classes](https://img.shields.io/badge/Risk_classes-GIRR_%C2%B7_CSR__NS_%C2%B7_EQ_%C2%B7_COM_%C2%B7_FX-0969da?style=flat-square)](#-the-five-risk-classes)
[![Parameters](https://img.shields.io/badge/Parameters-8_P__*_sheets-217346?style=flat-square)](Inputs#-parameter-sheets)
[![BIS check](https://img.shields.io/badge/BIS_check-2026--10--17-2ea44f?style=flat-square)](Regulatory-Sources#-the-bis-check)

</p>

> 📌 **Guide, not policy.** The `P_*` sheets of the [template](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/workbook/FRTB_Template.xlsx) and the [methodology](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#risk-weights-and-correlations) govern; where this page differs, the repository wins.

The buckets, risk weights and correlations of the five implemented risk
classes, as the `P_*` sheets of the template hold them. Every value is an
editable default with its MAR paragraph; the values were checked against the
BIS text on 2026-10-17. How the values are used is on
[Sensitivities-Based Method](Sensitivities-Based-Method).

---

<a id="-the-five-risk-classes"></a>

## 🗂️ The five risk classes

| Risk class | Code | Sheet | Buckets | Delta risk weights | Cross-bucket |
| --- | --- | --- | --- | --- | --- |
| General interest rate risk | `GIRR` | `P_GIRR` | Currency | 1.7%–1.1% by tenor; inflation and cross-currency basis 1.6% | 50% |
| Credit spread risk, non-securitization | `CSR_NS` | `P_CSR` | 1–18 | 0.5%–12% by bucket | Rating × sector |
| Equity risk | `EQ` | `P_EQ` | 1–13 | Spot 15%–70%; repo = spot / 100 | 15% / 0% / 45% / 75% |
| Commodity risk | `COM` | `P_COM` | 1–11 | 20%–80% by bucket | 20%; 0% with bucket 11 |
| Foreign exchange risk | `FX` | `P_FX` | Currency | 15% | 60% |

The scenario multipliers, the vega parameters, the liquidity horizons and the
vertices are on `P_General` (see
[Sensitivities-Based Method](Sensitivities-Based-Method#-correlation-scenarios)).

---

## 💶 GIRR

### Risk weights (MAR21.42–21.43)

| Tenor (years) | 0.25 | 0.5 | 1 | 2 | 3 | 5 | 10 | 15 | 20 | 30 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RW | 1.7% | 1.7% | 1.6% | 1.3% | 1.2% | 1.1% | 1.1% | 1.1% | 1.1% | 1.1% |

Inflation and cross-currency basis risk factors: 1.6%. With
`GIRR_SPECIFIED_CCY_DISCRETION`, all these weights, tenor, inflation and
cross-currency basis, are divided by √2 for EUR, USD, GBP, AUD, JPY, SEK, CAD
and the reporting currency (MAR21.44;
[decided interpretation 1](Regulatory-Basis#-interpretations-still-open)).

### Correlations

| Pair | Correlation | Parameter | Reference |
| --- | --- | --- | --- |
| Same curve, tenors `T_k`, `T_l` | `max( exp(−3% × abs(T_k − T_l) / min(T_k, T_l)), 40% )` | `THETA` 3%, `RHO_FLOOR` 40% | MAR21.46 |
| Different curves | the above × 99.9% (also between two inflation curves) | `RHO_DIFF_CURVE` | MAR21.45, MAR21.47 |
| Inflation vs yield | 40% | `RHO_INFLATION` | MAR21.48 |
| Cross-currency basis vs anything else | 0% | `RHO_XCCY` | MAR21.49 |
| Across currencies | 50% | `GAMMA` | MAR21.50 |

---

## 🏦 CSR non-securitization

### Buckets and risk weights (MAR21.51, MAR21.53 Table 4)

| Bucket | Sector | Quality | RW |
| --- | --- | --- | --- |
| 1 | Sovereigns including central banks, multilateral development banks | IG | 0.5% |
| 2 | Local government, government-backed non-financials, education, public administration | IG | 1.0% |
| 3 | Financials including government-backed financials | IG | 5.0% |
| 4 | Basic materials, energy, industrials, agriculture, manufacturing, mining | IG | 3.0% |
| 5 | Consumer goods and services, transportation and storage, administrative services | IG | 3.0% |
| 6 | Technology, telecommunications | IG | 2.0% |
| 7 | Health care, utilities, professional and technical activities | IG | 1.5% |
| 8 | Covered bonds | IG | 2.5% |
| 9 | Sovereigns including central banks, multilateral development banks | HY / NR | 2.0% |
| 10 | Local government, government-backed non-financials, education, public administration | HY / NR | 4.0% |
| 11 | Financials including government-backed financials | HY / NR | 12.0% |
| 12 | Basic materials, energy, industrials, agriculture, manufacturing, mining | HY / NR | 7.0% |
| 13 | Consumer goods and services, transportation and storage, administrative services | HY / NR | 8.5% |
| 14 | Technology, telecommunications | HY / NR | 5.5% |
| 15 | Health care, utilities, professional and technical activities | HY / NR | 5.0% |
| 16 | Other sector (no diversification) | — | 12.0% |
| 17 | IG indices | IG | 1.5% |
| 18 | HY indices | HY | 5.0% |

Bucket 8 uses 2.5%: the optional 1.5% for covered bonds rated AA- or better
(MAR21.53 fn 17) is not modeled. An override on `P_CSR` changes every
covered bond in the bucket, whatever its rating: use it only when all of
them are rated AA- or better.

### Correlations

Within a bucket (MAR21.54–21.55), the correlation is the product of three
factors:

| Factor | Same | Different | Parameter |
| --- | --- | --- | --- |
| Name | 100% | 35% (80% within the index buckets 17–18) | `RHO_NAME`, `RHO_NAME_INDEX` |
| Tenor | 100% | 65% | `RHO_TENOR` |
| Basis (bond vs CDS curve) | 100% | 99.9% | `RHO_BASIS` |

Across buckets (MAR21.57), the correlation is the rating factor times the
sector factor:

- **rating factor:** 50% between an IG and a HY/NR bucket when both are in
  1–15, otherwise 100% (`GAMMA_RATING`);
- **sector factor:** the table below (`CSR_GAMMA_SECTOR`), where buckets 9–15
  use the sector of 1–7.

| Sector | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 16 | 17 | 18 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **1** | 100% | 75% | 10% | 20% | 25% | 20% | 15% | 10% | 0% | 45% | 45% |
| **2** | 75% | 100% | 5% | 15% | 20% | 15% | 10% | 10% | 0% | 45% | 45% |
| **3** | 10% | 5% | 100% | 5% | 15% | 20% | 5% | 20% | 0% | 45% | 45% |
| **4** | 20% | 15% | 5% | 100% | 20% | 25% | 5% | 5% | 0% | 45% | 45% |
| **5** | 25% | 20% | 15% | 20% | 100% | 25% | 5% | 15% | 0% | 45% | 45% |
| **6** | 20% | 15% | 20% | 25% | 25% | 100% | 5% | 20% | 0% | 45% | 45% |
| **7** | 15% | 10% | 5% | 5% | 5% | 5% | 100% | 5% | 0% | 45% | 45% |
| **8** | 10% | 10% | 20% | 5% | 15% | 20% | 5% | 100% | 0% | 45% | 45% |
| **16** | 0% | 0% | 0% | 0% | 0% | 0% | 0% | 0% | 100% | 0% | 0% |
| **17** | 45% | 45% | 45% | 45% | 45% | 45% | 45% | 45% | 0% | 100% | 75% |
| **18** | 45% | 45% | 45% | 45% | 45% | 45% | 45% | 45% | 0% | 75% | 100% |

---

## 📈 Equity

### Buckets and risk weights (MAR21.72, MAR21.77 Table 10)

| Bucket | Size and region | Sector | Spot RW | Repo RW | Name correlation |
| --- | --- | --- | --- | --- | --- |
| 1 | Large cap, emerging market | Consumer goods and services, transportation, administrative services, health care, utilities | 55% | 0.55% | 15% |
| 2 | Large cap, emerging market | Telecommunications, industrials | 60% | 0.60% | 15% |
| 3 | Large cap, emerging market | Basic materials, energy, agriculture, manufacturing, mining | 45% | 0.45% | 15% |
| 4 | Large cap, emerging market | Financials, real estate, technology | 55% | 0.55% | 15% |
| 5 | Large cap, advanced economy | Consumer goods and services, transportation, administrative services, health care, utilities | 30% | 0.30% | 25% |
| 6 | Large cap, advanced economy | Telecommunications, industrials | 35% | 0.35% | 25% |
| 7 | Large cap, advanced economy | Basic materials, energy, agriculture, manufacturing, mining | 40% | 0.40% | 25% |
| 8 | Large cap, advanced economy | Financials, real estate, technology | 50% | 0.50% | 25% |
| 9 | Small cap, emerging market | All sectors | 70% | 0.70% | 7.5% |
| 10 | Small cap, advanced economy | All sectors | 50% | 0.50% | 12.5% |
| 11 | Other sector (no diversification) | — | 70% | 0.70% | — |
| 12 | Large cap, advanced economy indices | — | 15% | 0.15% | 80% |
| 13 | Other indices | — | 25% | 0.25% | 80% |

Within a bucket, spot and repo of the same name correlate at 99.9%
(`RHO_SPOT_REPO`, MAR21.78); between different names, the name correlation
of the bucket applies, times 99.9% when one is spot and the other repo.

### Cross-bucket correlations (MAR21.80)

| Pair of buckets | Correlation |
| --- | --- |
| Two buckets in 1–10 | 15% |
| Any bucket with bucket 11 | 0% |
| 12 with 13 | 75% |
| 12 or 13 with a bucket in 1–10 | 45% |

---

## 🛢️ Commodity

### Buckets, risk weights and commodity correlation (MAR21.82–21.83)

| Bucket | Commodity group | RW | Commodity correlation |
| --- | --- | --- | --- |
| 1 | Energy: solid combustibles | 30% | 55% |
| 2 | Energy: liquid combustibles | 35% | 95% |
| 3 | Energy: electricity and carbon trading | 60% | 40% |
| 4 | Freight | 80% | 80% |
| 5 | Metals: non-precious | 40% | 60% |
| 6 | Gaseous combustibles | 45% | 65% |
| 7 | Precious metals (including gold) | 20% | 55% |
| 8 | Grains and oilseed | 35% | 45% |
| 9 | Livestock and dairy | 25% | 15% |
| 10 | Softs and other agriculturals | 35% | 40% |
| 11 | Other commodity | 50% | 15% |

Within a bucket, the correlation is the commodity correlation of the bucket
(100% for the same commodity) × tenor 99% (`RHO_TENOR`) × delivery location
99.9% (`RHO_BASIS`). Across buckets: 20%, and 0% with bucket 11 (MAR21.85).

---

## 💱 FX

| Parameter | Value | Reference |
| --- | --- | --- |
| Risk weight | 15% | MAR21.87 |
| Cross-bucket correlation | 60% | MAR21.89 |
| Divisor for specified pairs | √2 | MAR21.88 |
| Curvature divisor (options not referencing the reporting currency; all FX with supervisory approval) | 1.5 | MAR21.98 |

Each currency other than the reporting currency is a bucket with one risk
factor; an FX row whose bucket is the reporting currency is rejected. The
specified pairs (`FX_SPECIFIED_PAIRS`, MAR21.88) are USD against EUR, JPY,
GBP, AUD, CAD, CHF, MXN, CNY, NZD, RUB, HKD, SGD, TRY, KRW, SEK, ZAR, INR,
NOK and BRL, plus EUR/JPY, EUR/GBP, EUR/CHF and JPY/AUD. Their first-order
crosses also qualify (MAR21.88, fn 23).

---

## 🔁 Changing a parameter

Every table on a `P_*` sheet starts with a `[TAG]` heading, then a header row
and the data rows. The engine reads the tables by tag. A blank or
non-numeric value, a blank key in a populated row or a gap inside a table
stops the run, and `Log` names the sheet, table, row and column (see
[Inputs](Inputs#-parameter-sheets)). `ResetParameters` rewrites every `P_*`
sheet with the defaults. With changed parameters, the regression test of
the sample portfolio no longer applies.

---

## 🔗 Related

- [Sensitivities-Based Method](Sensitivities-Based-Method) · [Worked Examples](Worked-Examples) · [Inputs](Inputs) · [Home](Home)
- Official text: [MAR21](https://www.bis.org/basel_framework/chapter/MAR/21.htm?inforce=20230101&published=20200327)
- Repository: [methodology, risk weights and correlations](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#risk-weights-and-correlations) · [`M_Setup` parameter tables](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/M_Setup.bas) · [`tests/regulatory_defaults.py`](https://github.com/danielep71/K-FRTB-ASA/blob/main/tests/regulatory_defaults.py)
