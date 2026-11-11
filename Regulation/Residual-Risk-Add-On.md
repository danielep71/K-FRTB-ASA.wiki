# 🧩 Residual Risk Add-On

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Chapter](https://img.shields.io/badge/Chapter-MAR23-1f3a5f?style=flat-square)](Regulatory-Sources)
[![Weights](https://img.shields.io/badge/Weights-Exotic_1.0%25_%C2%B7_Other_0.1%25-0969da?style=flat-square)](#-the-calculation)
[![Eligibility](https://img.shields.io/badge/Eligibility-user_input-6E7781?style=flat-square)](#-what-the-workbook-does-not-decide)

</p>

> 📌 **Guide, not policy.** [docs/methodology.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#-residual-risk-add-on-mar23) governs; where this page differs, the repository wins.

The residual risk add-on (RRAO) is a simple, conservative charge for risks
the sensitivities-based method and the default risk charge do not capture.
It is calculated separately for every instrument bearing residual risk, on
top of the other two components (MAR23.1).

---

## 🧭 What is in scope (MAR23.2–MAR23.6)

| Category | What it means | Examples in MAR23 |
| --- | --- | --- |
| **Exotic underlying** (MAR23.3) | Trading book instruments whose underlying is outside the delta, vega, curvature and DRC risk factors | Longevity risk, weather, natural disasters, future realized volatility |
| **Other residual risks** (MAR23.4–23.5) | Instruments with vega or curvature risk whose payoff cannot be replicated by vanilla options on a single underlying, and certain instruments of the correlation trading portfolio | Gap risk (barrier, Asian, digital options), correlation risk (basket, spread, quanto options), behavioral risk (retail prepayment or exercise decisions) |

Some features do not bring an instrument into the RRAO by themselves, for
example cheapest-to-deliver options, smile risk and dividend risk (MAR23.6).
Exact back-to-back trades are excluded, and listed or centrally clearable
instruments are excluded from the other residual risks but not from the
exotic underlyings (MAR23.7).

---

## 🧮 The calculation

The RRAO is the simple sum of gross notionals times a risk weight (MAR23.8):

```text
RRAO = sum over instruments of  gross notional x RW
```

| Category | Code on `In_RRAO` | RW | Parameter on `P_RRAO` |
| --- | --- | --- | --- |
| Exotic underlying | `EXOTIC` | 1.0% | `RRAO_RW` / `EXOTIC` |
| Other residual risks | `OTHER` | 0.1% | `RRAO_RW` / `OTHER` |

- **Gross notional:** the full notional of the instrument, not netted
  against other instruments and never negative. A negative gross notional is
  rejected.
- **No offset:** the RRAO is added to the SBM and the DRC; nothing in it
  reduces them, and they do not reduce it.

The sample portfolio has three RRAO rows: a weather derivative (`EXOTIC`,
5,000,000), a correlation basket option and a behavioral prepayment option
(`OTHER`, 20,000,000 and 7,500,000):

```text
RRAO = 1.0% x 5,000,000 + 0.1% x (20,000,000 + 7,500,000) = 50,000 + 27,500 = 77,500
```

---

## 🚫 What the workbook does not decide

**Eligibility is an input.** The user decides whether an instrument bears
residual risk and in which category; K-FRTB-ASA does not classify
instruments. MAR23.8 also requires that the RRAO scope does not change the
risk factors covered by delta, vega, curvature and DRC: an RRAO instrument
still contributes its sensitivities to the SBM.

Supervisors may add a Pillar 2 charge where the RRAO is not prudent enough
(MAR23.8); that is outside the workbook.

---

## 🗂️ Where it appears in the workbook

| Sheet | What |
| --- | --- |
| `In_RRAO` | `ID`, `Category`, `GrossNotional`, `Comment` |
| `Out_Summary` | `RRAO` |
| `Results` | **Residual risk add-on** in the capital requirement block |
| `Log` | `Unknown RRAO category …`, `Gross notional is not numeric …`, `Gross notional must be non-negative …` |

---

## 🔗 Related

- [FRTB-SA Overview](FRTB-SA-Overview) · [Worked Examples](Worked-Examples) · [Inputs](Inputs#-in_rrao) · [Home](Home)
- Official text: [MAR23](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/23/inforce/2023-01-01/published/2020-03-27)
- Repository: [methodology, RRAO](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#-residual-risk-add-on-mar23) · [`CORE_RRAO`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/CORE_RRAO.bas)
