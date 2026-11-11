# 💳 Default Risk Charge

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Chapter](https://img.shields.io/badge/Chapter-MAR22-1f3a5f?style=flat-square)](Regulatory-Sources)
[![Scope](https://img.shields.io/badge/Scope-Non--securitizations-0969da?style=flat-square)](#-scope)
[![Buckets](https://img.shields.io/badge/Buckets-CORP_%C2%B7_SOV_%C2%B7_LGM-0969da?style=flat-square)](#-buckets-and-risk-weights)

</p>

> 📌 **Guide, not policy.** [docs/methodology.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#-default-risk-capital-non-securitizations-mar22) governs; where this page differs, the repository wins.

The default risk capital requirement (DRC) captures **jump-to-default** risk:
the loss if an issuer defaults, which credit spread sensitivities do not
capture. This page follows the calculation for non-securitizations from a
position to the DRC total.

---

## 📦 Scope

| Category of MAR22 | K-FRTB-ASA |
| --- | --- |
| Non-securitizations | Implemented |
| Securitizations (non-correlation trading portfolio) | Not implemented |
| Correlation trading portfolio | Not implemented |

Positions enter on `In_DRC`, one row per position, with signed amounts: a
short has a negative notional and market value. The results appear on
`Out_DRC`.

---

## 🧭 The calculation in one picture

```text
position ──► gross JTD = LGD x notional + (market value - notional)   (MAR22.11-22.13)
         ──► x maturity scaling min(max(M, 0.25), 1)                    (MAR22.15-22.18)
         ──► net per obligor: shorts offset longs of the same or a more senior rank  (MAR22.19)
         ──► per bucket: HBR, weighted net long - HBR x weighted net short          (MAR22.22-22.26)
         ──► DRC = sum of the buckets
```

---

## 1️⃣ Gross jump-to-default (MAR22.11–22.13)

For each position:

```text
JTD = LGD x notional + (market value - notional)
```

- **Longs** (notional ≥ 0): JTD floored at zero.
- **Shorts** (notional < 0): JTD capped at zero.
- The amounts are signed, so the formula works for both directions.

The LGD comes from the seniority (MAR22.12), unless the row's `LGD` column
overrides it:

| Seniority | Code | LGD | Rank |
| --- | --- | --- | --- |
| Equity | `EQUITY` | 100% | 1 (most junior) |
| Non-senior debt | `NON_SENIOR` | 100% | 2 |
| Senior debt | `SENIOR` | 75% | 3 |
| Covered bonds | `COVERED` | 25% | 4 (most senior) |

## 2️⃣ Maturity scaling (MAR22.15–22.18)

Each JTD is multiplied by:

```text
w = min( max(M, 0.25), 1 ) / 1
```

`M` is the maturity in years; three months is the floor and one year the
capital horizon (`MIN_MATURITY` and `MAX_MATURITY` on `P_DRC`). A blank
maturity is read as one year. Cash equity (`EQUITY`) takes three months or
at least one year (MAR22.16 and its FAQ); any other maturity rejects the row
([interpretation 4](Regulatory-Basis#-interpretations-still-open)).

## 3️⃣ Netting per obligor (MAR22.19)

Long and short positions to the **same obligor** may offset, but a short
offsets a long only when the short ranks the **same as or junior to** the
long. K-FRTB-ASA applies the shorts from the most junior rank upward, which
maximizes the eligible offset:

```text
for rank = 1 (most junior) to 4 (most senior):
    pool   = pool + shorts at this rank
    used   = min(longs at this rank, pool)
    net long  = net long + longs at this rank - used
    pool   = pool - used
net short = what is left in the pool
```

All positions of an obligor must name the same bucket (MAR22.22): an
obligor split across buckets is logged as an error and skipped with all its
positions. When the credit qualities differ, the worst one, with the highest
risk weight, applies with a warning (MAR22.24;
[interpretation 4](Regulatory-Basis#-interpretations-still-open)).

<a id="-buckets-and-risk-weights"></a>

## 4️⃣ Buckets and risk weights

### Buckets (MAR22.22)

| Code | Bucket |
| --- | --- |
| `CORP` | Corporates |
| `SOV` | Sovereigns |
| `LGM` | Local governments and municipalities |

### Risk weights by credit quality (MAR22.24, Table 2)

| Credit quality | `AAA` | `AA` | `A` | `BBB` | `BB` | `B` | `CCC` | `UNRATED` | `DEFAULTED` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RW | 0.5% | 2% | 3% | 6% | 15% | 30% | 50% | 15% | 100% |

## 5️⃣ Bucket charge (MAR22.22–22.26)

Within each bucket, the **hedge benefit ratio** recognizes shorts only in
proportion to the longs:

```text
HBR   = sum net long / ( sum net long + sum |net short| )
DRC_b = max( sum RW x net long  -  HBR x sum RW x |net short| , 0 )
```

The DRC total is the **simple sum** of the bucket charges: no offset between
buckets. If a bucket has neither longs nor shorts, its HBR is 0.

---

## 🗂️ Where each step appears in the workbook

`Out_DRC` holds two tables:

| Table | Columns |
| --- | --- |
| Per obligor, after seniority netting | `Obligor`, `Bucket`, `CreditQuality`, `RW`, `NetLong`, `NetShort` |
| Per bucket | `Bucket`, `NetLong`, `NetShort`, `HBR`, `WeightedLong`, `WeightedShort`, `DRC` |

The DRC total appears as `DRC_NONSEC` on `Out_Summary` and as **DRC
(non-securitization)** on `Results`. A worked example with the sample
portfolio is on [Worked Examples](Worked-Examples#-default-risk-charge).

---

## 🔗 Related

- [FRTB-SA Overview](FRTB-SA-Overview) · [Worked Examples](Worked-Examples) · [Inputs](Inputs#-in_drc) · [Home](Home)
- Official text: [MAR22](https://www.bis.org/basel_framework/chapter/MAR/22.htm?inforce=20230101&published=20200327)
- Repository: [methodology, DRC](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#-default-risk-capital-non-securitizations-mar22) · [`CORE_DRC`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/CORE_DRC.bas)
