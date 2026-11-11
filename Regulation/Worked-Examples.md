# 🧪 Worked Examples

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Portfolio](https://img.shields.io/badge/Portfolio-synthetic_sample-6E7781?style=flat-square)](#-the-sample-portfolio)
[![Total](https://img.shields.io/badge/Total-3%2C877%2C793_EUR-1f3a5f?style=flat-square)](#-the-totals)
[![Regression](https://img.shields.io/badge/Regression-52_items-2ea44f?style=flat-square)](Test-Catalogue)

</p>

> 📌 **Guide, not policy.** The expected values embedded in [`M_Setup`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/M_Setup.bas) and the [independent reference](https://github.com/danielep71/K-FRTB-ASA/blob/main/tests/frtb_reference.py) govern; where this page differs, the repository wins.

This page works through parts of the sample portfolio by hand, with the
formulas of the regulation pages, and shows that the result is the figure the
workbook writes. The sample portfolio is **synthetic**, written for the
project; the amounts are in EUR, the default reporting currency, with every
discretion off and the default parameters.

These are illustrative calculations, not published regulatory examples: they
show how the formulas combine, not that the reading of MAR21–MAR23 is right
(see [Validation Approach](Validation-Approach)).

---

## 📦 The sample portfolio

| Sheet | Rows | Content |
| --- | --- | --- |
| `In_Delta` | 36 | GIRR EUR and USD curves, inflation and cross-currency basis; CSR sovereign, regional, bank, high-yield, other-sector and index names; equity single names, repo and an index; Brent, WTI, gold and power; USD, GBP, JPY and CHF |
| `In_Vega` | 10 | Swaptions, a bond option, single-stock and index options, an oil option, FX options |
| `In_Curvature` | 9 | CVR+ and CVR− for the same option books |
| `In_DRC` | 10 | Sovereign, bank, corporate, regional, unrated and covered bond positions, long and short |
| `In_RRAO` | 3 | A weather derivative, a correlation basket option, a behavioral prepayment option |

`LoadSampleData` writes it again on a workbook whose inputs were changed.

---

## 💱 FX delta

Four FX rows, each its own bucket with one risk factor (MAR21.14):

| Bucket | Sensitivity | RW | WS = RW × s | K<sub>b</sub> | S<sub>b</sub> |
| --- | --- | --- | --- | --- | --- |
| USD | 3,000,000 | 15% | 450,000 | 450,000 | 450,000 |
| GBP | −1,500,000 | 15% | −225,000 | 225,000 | −225,000 |
| JPY | 800,000 | 15% | 120,000 | 120,000 | 120,000 |
| CHF | −400,000 | 15% | −60,000 | 60,000 | −60,000 |

With one risk factor, `K_b = |WS|` and `S_b = WS`. Across buckets, with a
single `γ` for every pair:

```text
sum K_b^2                 = 450,000^2 + 225,000^2 + 120,000^2 + 60,000^2 = 271,125,000,000
sum_{b != c} S_b S_c      = (sum S_b)^2 - sum S_b^2 = 285,000^2 - 271,125,000,000 = -189,900,000,000
```

| Scenario | γ | Radicand | FX delta charge | Workbook (`FX`, `DELTA`) |
| --- | --- | --- | --- | --- |
| Medium | 60% | 271,125,000,000 − 0.60 × 189,900,000,000 = 157,185,000,000 | 396,465.64 | 396,465.635333 |
| High | min(1.25 × 60%, 1) = 75% | 271,125,000,000 − 0.75 × 189,900,000,000 = 128,700,000,000 | 358,747.82 | 358,747.822293 |
| Low | max(2 × 60% − 1, 0.75 × 60%) = 45% | 271,125,000,000 − 0.45 × 189,900,000,000 = 185,670,000,000 | 430,894.42 | 430,894.418622 |

The positions offset, so the **low** scenario gives the largest charge.

---

## 📈 Equity bucket 8, delta

Three rows in bucket 8 (large cap, advanced economy, financials): spot RW
50%, repo RW 0.5%, name correlation 25% (MAR21.77–21.78).

| Row | Risk factor | Sensitivity | RW | WS |
| --- | --- | --- | --- | --- |
| D022 | BANK_A spot | 2,000,000 | 50% | 1,000,000 |
| D023 | BANK_B spot | −1,200,000 | 50% | −600,000 |
| D024 | BANK_A repo | 50,000 | 0.5% | 250 |

Medium correlations:

| Pair | ρ |
| --- | --- |
| BANK_A spot – BANK_B spot | 25% (different names) |
| BANK_A spot – BANK_A repo | 99.9% (same name, spot vs repo) |
| BANK_B spot – BANK_A repo | 25% × 99.9% = 24.975% |

```text
sum WS^2            = 1,000,000^2 + 600,000^2 + 250^2               = 1,360,000,062,500
2 x sum rho WS WS   = 2 x (0.25 x 1,000,000 x (-600,000)
                         + 0.999 x 1,000,000 x 250
                         + 0.24975 x (-600,000) x 250)              =  -299,575,425,000
K_8                 = sqrt(1,060,424,637,500)                       =        1,029,769.22
S_8                 = 1,000,000 - 600,000 + 250                     =          400,250
```

`Out_Buckets` shows the same row: `EQ | DELTA | MEDIUM | 8 | 1,029,769.22 |
400,250 | 3`. The equity delta charge then aggregates bucket 8 with buckets 5,
11 (other sector, added outside the square root) and 12.

---

## 💳 Default risk charge

### Gross JTD, maturity scaling and netting

| Obligor | Position | Seniority (LGD) | Notional | Market value | M | JTD | Scaled |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ITALY | J001 long | Senior (75%) | 10,000,000 | 9,800,000 | 5 | 0.75 × 10,000,000 − 200,000 = 7,300,000 | 7,300,000 |
| GERMANY | J002 short | Senior (75%) | −5,000,000 | −5,100,000 | 10 | 0.75 × (−5,000,000) − 100,000 = −3,850,000 | −3,850,000 |
| BANK_A | J003 long | Senior (75%) | 4,000,000 | 4,050,000 | 3 | 3,000,000 + 50,000 = 3,050,000 | 3,050,000 |
| BANK_A | J004 long | Equity (100%) | 2,000,000 | 2,000,000 | 1 | 2,000,000 | 2,000,000 |
| BANK_A | J005 short | Senior (75%) | −3,000,000 | −3,020,000 | 0.5 | −2,250,000 − 20,000 = −2,270,000 | × 0.5 = −1,135,000 |
| CONSUMER_X | J007 long | Senior (75%) | 1,000,000 | 950,000 | 0.1 | 750,000 − 50,000 = 700,000 | × 0.25 = 175,000 |

**BANK_A** has a senior short of 1,135,000. A short offsets longs of the same
or a more senior rank (MAR22.19), so it nets against the senior long only:

```text
senior long 3,050,000 - senior short 1,135,000 = 1,915,000
equity long 2,000,000 (more junior than the short: not offset)
net long BANK_A = 1,915,000 + 2,000,000 = 3,915,000
```

**CONSUMER_X**'s maturity of 0.1 years is floored at three months: × 0.25.

### Bucket charges

| Bucket | Obligors (RW) | Net long | Net short | HBR | Weighted long | Weighted short | DRC<sub>b</sub> |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SOV | ITALY (BBB 6%), GERMANY (AAA 0.5%) | 7,300,000 | 3,850,000 | 0.654709 | 438,000 | 19,250 | 425,396.86 |
| CORP | BANK_A (A 3%), BANK_B (BBB 6%), CONSUMER_X (BB 15%), MISC_CO (unrated 15%), BANK_Z (CCC 50%) | 4,545,000 | 1,450,000 | 0.758132 | 246,950 | 87,000 | 180,992.54 |
| LGM | REGION_X (AA 2%) | 1,510,000 | 0 | 1 | 30,200 | 0 | 30,200.00 |

For SOV:

```text
HBR   = 7,300,000 / (7,300,000 + 3,850,000)            = 0.654709
DRC_b = 6% x 7,300,000 - 0.654709 x 0.5% x 3,850,000   = 438,000 - 12,603.14 = 425,396.86
```

```text
DRC = 425,396.86 + 180,992.54 + 30,200.00 = 636,589.40          (DRC_NONSEC = 636,589.396433)
```

---

## 🧩 Residual risk add-on

```text
RRAO = 1.0% x 5,000,000 (EXOTIC) + 0.1% x (20,000,000 + 7,500,000) (OTHER)
     = 50,000 + 27,500 = 77,500                                  (RRAO = 77,500)
```

---

## 🧾 The totals

Capital by risk class, component and scenario, as on `Results` (rounded to
the unit):

| Risk class | Component | Low | Medium | High |
| --- | --- | --- | --- | --- |
| GIRR | Delta | 60,424 | 56,980 | 53,315 |
| GIRR | Vega | 323,277 | 319,772 | 316,228 |
| GIRR | Curvature | 33,354 | 33,912 | 34,460 |
| CSR_NS | Delta | 62,844 | 48,261 | 60,572 |
| CSR_NS | Vega | 60,000 | 60,000 | 60,000 |
| CSR_NS | Curvature | 5,000 | 5,000 | 5,000 |
| EQ | Delta | 1,156,963 | 1,109,540 | 1,059,848 |
| EQ | Vega | 367,879 | 348,369 | 327,700 |
| EQ | Curvature | 45,747 | 44,238 | 42,676 |
| COM | Delta | 352,785 | 366,440 | 379,605 |
| COM | Vega | 120,000 | 120,000 | 120,000 |
| COM | Curvature | 10,000 | 10,000 | 10,000 |
| FX | Delta | 430,894 | 396,466 | 358,748 |
| FX | Vega | 134,536 | 120,416 | 104,403 |
| FX | Curvature | 0 | 0 | 0 |
| **SBM total** | | **3,163,703** | 3,039,394 | 2,932,556 |

CSR delta in the high scenario uses the alternative `S_b` (`ALT_SB`): its
cross-bucket radicand is negative with the standard `S_b`.

FX curvature is zero in every scenario:

- **USD:** both CVRs are negative (−40,000 and −35,000), so `K_b = 0`. The
  tie goes to the downward scenario, and `S_b = −35,000`.
- **GBP:** `K_b = 15,000`, upward, with `S_b = 15,000`.
- **Across buckets:** with `γ² = 36%` (medium), the cross term
  `2 × 0.36 × (−35,000) × 15,000 = −378,000,000` exceeds
  `sum K_b² = 225,000,000`. The radicand is floored at zero (MAR21.5); low
  and high give the same.

| Item | Value |
| --- | --- |
| Binding scenario | Low |
| SBM | 3,163,703.42 |
| DRC (non-securitization) | 636,589.40 |
| Residual risk add-on | 77,500.00 |
| **Total capital requirement** | **3,877,792.81** |
| RWA = 12.5 × total (MAR20.1; not written by the workbook) | 48,472,410.16 |

These 52 values, to six decimals, are the `Test_Expected` items of the
in-workbook regression test (see [Test Catalogue](Test-Catalogue)).

---

## 🔗 Related

- [Sensitivities-Based Method](Sensitivities-Based-Method) · [Risk Classes and Parameters](Risk-Classes-and-Parameters) · [Default Risk Charge](Default-Risk-Charge) · [Residual Risk Add-On](Residual-Risk-Add-On) · [Home](Home)
- Repository: [sample portfolio and expected values in `M_Setup`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/M_Setup.bas) · [hand-calculated tests](https://github.com/danielep71/K-FRTB-ASA/blob/main/tests/test_reference.py)
