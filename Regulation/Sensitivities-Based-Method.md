# 🧮 Sensitivities-Based Method

<p align="center">

[![Section](https://img.shields.io/badge/Section-Regulation-1f3a5f?style=flat-square)](Home)
[![Chapter](https://img.shields.io/badge/Chapter-MAR21-1f3a5f?style=flat-square)](Regulatory-Sources)
[![Measures](https://img.shields.io/badge/Measures-Delta_%C2%B7_Vega_%C2%B7_Curvature-0969da?style=flat-square)](#-the-three-measures)
[![Scenarios](https://img.shields.io/badge/Scenarios-Low_%C2%B7_Medium_%C2%B7_High-0969da?style=flat-square)](#-correlation-scenarios)

</p>

> 📌 **Guide, not policy.** [docs/methodology.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#-sensitivities-based-method) governs; where this page differs, the repository wins.

The sensitivities-based method (SBM) turns sensitivities to prescribed risk
factors into a capital requirement. This page follows the calculation from
the input rows to the SBM total: risk factors, netting, weighting,
aggregation within and across buckets, curvature, and the three correlation
scenarios. The risk weights and correlations of each risk class are on
[Risk Classes and Parameters](Risk-Classes-and-Parameters).

---

## 🧭 The calculation in one picture

```text
input rows ──► net per risk factor ──► WS_k = RW_k x s_k ──► K_b, S_b per bucket
           ──► across buckets per risk class ──► delta + vega + curvature
           ──► sum over risk classes, per correlation scenario
           ──► SBM = max(low, medium, high)                           (MAR21.4-21.7)
```

The same steps run for delta and vega. Curvature uses CVRs instead of
weighted sensitivities and its own aggregation. Each step is repeated for
every risk class and, from the bucket level up, for each of the three
correlation scenarios.

---

## 🎯 Risk factors

A risk factor is the variable a sensitivity is measured against. Its
dimensions depend on the risk class (MAR21.8–MAR21.14):

| Risk class | Bucket | Delta risk factor | Vega risk factor | Curvature risk factor |
| --- | --- | --- | --- | --- |
| GIRR | Currency | Curve (qualifier) × tenor, or the inflation or cross-currency basis curve | Option maturity × underlying residual maturity | One per currency: all curves shifted together; no inflation or cross-currency basis curvature |
| CSR_NS | 1–18 | Issuer or index × tenor × bond or CDS curve | Issuer × option maturity | One per issuer: bond and CDS curves together |
| EQ | 1–13 | Issuer or index × spot or repo | Issuer × option maturity | One per issuer |
| COM | 1–11 | Commodity × tenor × delivery location | Commodity × option maturity | One per commodity: all delivery locations together |
| FX | Currency | The currency against the reporting currency | Currency × option maturity | One per currency |

The regulatory vertices are on `P_General`:

| Grid | Vertices (years) | Reference |
| --- | --- | --- |
| GIRR tenors | 0.25, 0.5, 1, 2, 3, 5, 10, 15, 20, 30 | MAR21.8(1) |
| CSR tenors | 0.5, 1, 3, 5, 10 | MAR21.9(1) |
| Commodity tenors | 0, 0.25, 0.5, 1, 2, 3, 5, 10, 15, 20, 30 | MAR21.13(1) |
| Vega option maturities (and GIRR underlying maturities) | 0.5, 1, 3, 5, 10 | MAR21.8(4) |

A tenor or maturity that is not a regulatory vertex is rejected, with the
row named on `Log`. The workbook does not interpolate onto the grid: that is
part of producing the sensitivity.

---

## 📏 Sensitivities

The workbook does not compute sensitivities: they are inputs, in the
reporting currency, and must follow MAR21.19–MAR21.26. Examples:

| Input | Definition |
| --- | --- |
| GIRR delta | Change in present value for a 1 bp shift of the curve at the tenor, divided by 0.0001 |
| Equity delta | Change in present value for a 1% relative shift of the spot price, divided by 0.01 |
| Vega | Vega times implied volatility (MAR21.25) |
| Curvature | CVR+ and CVR− per risk factor, net across instruments, positive for a loss (MAR21.5) |

Rows with the same risk factor are **netted first** (MAR21.4(2)), so two
rows on the same curve and tenor count as one sensitivity.

---

## 🧮 The three measures

### Delta and vega (MAR21.4)

For each risk factor `k` in bucket `b`, the weighted sensitivity is:

```text
WS_k = RW_k x s_k
```

Within a bucket:

```text
K_b = sqrt( max(0, sum_k WS_k^2 + sum_k sum_{l != k} rho_kl WS_k WS_l) )
S_b = sum_k WS_k
```

Across the buckets of a risk class:

```text
Charge = sqrt( sum_b K_b^2 + sum_b sum_{c != b} gamma_bc S_b S_c )
```

**Alternative `S_b`.** If the cross-bucket radicand is negative, every bucket
uses the alternative specification (MAR21.4(5)(b)):

```text
S_b = max( min(sum_k WS_k, K_b), -K_b )
```

`Out_Buckets` marks those rows `ALT_SB` and `Out_RiskClass` sets
`AltSbUsed = Y`. The sample portfolio triggers it for CSR delta in the high
scenario.

**Other-sector buckets.** CSR bucket 16 and equity bucket 11 do not
diversify: `K_b = sum_k |WS_k|`, and the bucket is added to the risk-class
charge outside the square root (MAR21.56, MAR21.79). `Out_Buckets` marks them
`OTHER`.

### Vega correlations

Within a bucket, vega uses only the dimension its risk factors share with
delta (MAR21.94 and its FAQ):

```text
rho_kl              = min( rho_option_maturity x rho_underlying, 1 )
rho_option_maturity = exp( -1% x |T_k - T_l| / min(T_k, T_l) )
```

`rho_underlying` is the name correlation for CSR and equity and the commodity
correlation for commodity. For GIRR, it uses the underlying residual maturity
with the same exponential formula, without a floor (MAR21.93). Across
buckets, vega uses the delta correlations (MAR21.95).

The vega risk weight depends on the liquidity horizon `LH` of the risk class
(MAR21.92, Table 13):

```text
RW_vega = min( 55% x sqrt(LH / 10), 100% )
```

| Risk class | LH (days) | RW_vega |
| --- | --- | --- |
| GIRR | 60 | 100% |
| CSR_NS | 120 | 100% |
| Equity, large cap and indices (buckets 1–8, 12, 13) | 20 | 77.78% |
| Equity, small cap and other (buckets 9–11) | 60 | 100% |
| Commodity | 120 | 100% |
| FX | 40 | 100% |

### Curvature (MAR21.5)

Curvature takes two inputs per risk factor, CVR+ and CVR− (the loss beyond
the delta effect for an upward and a downward shock). Within a bucket, for
the upward scenario:

```text
K_b+ = sqrt( max(0, sum_k max(CVR_k+, 0)^2
                    + sum_k sum_{l != k} rho_kl CVR_k+ CVR_l+ psi(CVR_k+, CVR_l+)) )
```

and similarly `K_b−`. The bucket takes `K_b = max(K_b+, K_b−)`:

- the bucket uses the scenario with the larger `K_b`;
- on a tie, the upward scenario if `sum CVR+ > sum CVR−`, otherwise the
  downward one;
- `S_b` is the sum of the CVRs of the selected scenario;
- `Out_Buckets` marks the choice `UP` or `DOWN`.

Across buckets:

```text
Charge = sqrt( max(0, sum_b K_b^2 + sum_b sum_{c != b} gamma_bc S_b S_c psi(S_b, S_c)) )
```

`psi(x, y)` is 0 when both arguments are negative, otherwise 1. Curvature
correlations are the delta correlations **squared**, within and across
buckets (MAR21.100–21.101). Within a bucket, they too use only the shared
dimension: the name correlation for CSR and equity, the commodity
correlation for commodity. For other-sector buckets,
`K_b = max(sum max(CVR+, 0), sum max(CVR−, 0))`.

The curvature risk weights of MAR21.98–MAR21.99 are not used: the CVRs are
computed by the bank and already contain the shock, sized as the
[curvature input contract](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#curvature-input-contract-mar215-mar2198-mar2199)
states (FX and equity: a relative shift equal to the delta risk weight;
GIRR, CSR and commodity: a parallel shift by the bucket's highest delta risk
weight). The workbook takes no position on whether the √2 discretions reduce
the curvature shock. The one exception is the optional FX divisor of 1.5
([Regulatory Basis](Regulatory-Basis#-discretions)).

---

<a id="-correlation-scenarios"></a>

## 🎚️ Correlation scenarios

Every correlation, `ρ` and `γ`, after squaring for curvature, is transformed
for three scenarios (MAR21.6):

| Scenario | Correlation | Parameter on `P_General` |
| --- | --- | --- |
| High | `min(1.25 × ρ, 1)` | `HIGH_MULTIPLIER` = 1.25 |
| Medium | `ρ` | — |
| Low | `max(2 × ρ − 1, 0.75 × ρ)` | `LOW_MULTIPLIER` = 0.75 |

For each scenario, the delta, vega and curvature charges of every risk class
are added. The SBM capital is the **largest** of the three totals (MAR21.7).
`Results` and `Out_Summary` show all three totals and the binding scenario.
Ties resolve in the order low, medium, high, a reporting convention since
the capital is the same; `Results` notes a tie.

> [!NOTE]
> A higher correlation does not always mean a higher charge. Where long and
> short positions offset, a higher correlation lowers the charge; that is why
> all three scenarios are computed.

---

## 🗂️ Where each step appears in the workbook

| Step | Sheet | Columns |
| --- | --- | --- |
| Netting, `K_b`, `S_b`, risk factor count, notes | `Out_Buckets` | `RiskClass`, `Component`, `Scenario`, `Bucket`, `Kb`, `Sb`, `RiskFactors`, `Note` |
| Charge per risk class and measure | `Out_RiskClass` | `RiskClass`, `Component`, `Scenario`, `Capital`, `Buckets`, `AltSbUsed` |
| Totals per scenario, binding scenario | `Results`, `Out_Summary` | `SBM_LOW`, `SBM_MEDIUM`, `SBM_HIGH`, `SBM_SCENARIO`, `SBM` |
| Rejected rows | `Log` | `Level`, `Source`, `Message` |

See [Outputs and Log](Outputs-and-Log).

---

## 🔗 Related

- [Risk Classes and Parameters](Risk-Classes-and-Parameters) · [Worked Examples](Worked-Examples) · [Inputs](Inputs) · [Home](Home)
- Official text: [MAR21](https://www.bis.org/basel_framework/chapter/MAR/21.htm?inforce=20230101&published=20200327)
- Repository: [methodology, SBM](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/methodology.md#-sensitivities-based-method) · [`CORE_SBM`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/CORE_SBM.bas)
