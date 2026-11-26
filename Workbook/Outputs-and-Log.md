# 📤 Outputs and Log

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Output sheets](https://img.shields.io/badge/Output_sheets-6-0969da?style=flat-square)
![Rewritten](https://img.shields.io/badge/Rewritten-every_run-217346?style=flat-square)
![Rejected rows](https://img.shields.io/badge/Rejected_rows-always_logged-B60205?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#sheets) and the engine modules govern; where this page differs, the repository wins.

What each output sheet holds after **Run FRTB-SA**, how to read it, and the
messages `Log` can show. Every output sheet is rewritten on every run and
cleared first; output headers sit in row 5 and the data start in row 6, in
columns C onward.

---

## 🧾 Results

The page to read first.

| Part | Content |
| --- | --- |
| Capital table | One row per risk class and component (`GIRR` `DELTA`, `GIRR` `VEGA`, `GIRR` `CURVATURE`, … `FX` `CURVATURE`), with the columns **Low**, **Medium** and **High**; then an **SBM total** row. The binding scenario's total is in red |
| Capital requirement | **Binding correlation scenario**, **SBM capital (max over scenarios)**, **DRC (non-securitization)**, **Residual risk add-on**, **Total capital requirement** |
| Run note | `Last run <date time> - <n> error(s), <m> warning(s) on Log`, highlighted when there are errors |
| Tie note | Only when two or three scenarios give the same SBM total: `Scenario tie (<scenarios>): same SBM total, <scenario> reported; ties resolve in the order low, medium, high` |

After a failed run, the table area shows `Run failed (see the Log sheet):
<reason>` instead. Before any run, or after **Clear outputs**, it shows
`No results yet: press Run FRTB-SA.`

The workbook writes capital, not RWA: RWA = 12.5 × the total
([FRTB-SA Overview](FRTB-SA-Overview#-the-capital-formula)).

---

## 🔑 Out_Summary

Key/value results, read by the regression test and by automation.

| Item | Value |
| --- | --- |
| `SBM_LOW`, `SBM_MEDIUM`, `SBM_HIGH` | SBM total per scenario |
| `SBM_SCENARIO` | `LOW`, `MEDIUM` or `HIGH`: the binding scenario |
| `SBM` | The SBM capital |
| `DRC_NONSEC` | The DRC for non-securitizations |
| `RRAO` | The residual risk add-on |
| `TOTAL` | SBM + DRC + RRAO |
| `ERRORS`, `WARNINGS` | The counts on `Log` |

---

## 🎚️ Out_RiskClass

One row per risk class, component and scenario: 5 × 3 × 3 = 45 rows.

| Column | Caption | Content |
| --- | --- | --- |
| `RiskClass` | Risk class | `GIRR`, `CSR_NS`, `EQ`, `COM`, `FX` |
| `Component` | Component | `DELTA`, `VEGA`, `CURVATURE` |
| `Scenario` | Scenario | `LOW`, `MEDIUM`, `HIGH` |
| `Capital` | Capital | The charge of the risk class for the component and scenario |
| `Buckets` | Buckets | Number of buckets with risk factors |
| `AltSbUsed` | Alternative Sb used | `Y` when the alternative `S_b` of MAR21.4(5)(b) applied |

---

## 🪣 Out_Buckets

One row per bucket with risk factors, for every component and scenario.

| Column | Caption | Content |
| --- | --- | --- |
| `RiskClass` | Risk class | As above |
| `Component` | Component | As above |
| `Scenario` | Scenario | As above |
| `Bucket` | Bucket | Currency or bucket number |
| `Kb` | Kb | `K_b` of the bucket |
| `Sb` | Sb | `S_b` of the bucket (the alternative value when `ALT_SB`) |
| `RiskFactors` | Risk factors | Number of risk factors after netting |
| `Note` | Note | `ALT_SB` (alternative `S_b`), `UP` / `DOWN` (curvature scenario chosen), `OTHER` (other-sector bucket, no diversification) |

This is where a bank's bucket figures can be compared one by one. See
[Sensitivities-Based Method](Sensitivities-Based-Method).

---

## 💳 Out_DRC

Two tables side by side.

**Per obligor** (from column C), after seniority netting:

| Column | Caption | Content |
| --- | --- | --- |
| `Obligor` | Obligor | As entered |
| `Bucket` | Bucket | `CORP`, `SOV` or `LGM`, shared by all the obligor's positions |
| `CreditQuality` | Credit quality | The worst credit quality among the obligor's positions |
| `RW` | RW | Risk weight of the credit quality |
| `NetLong` | Net long | Scaled JTD left long after netting |
| `NetShort` | Net short | Scaled JTD left short after netting, as a positive amount |

**Per bucket** (from column J):

| Column | Caption | Content |
| --- | --- | --- |
| `Bucket` | Bucket | `CORP`, `SOV`, `LGM` |
| `NetLong`, `NetShort` | Net long, Net short | Sums over the obligors of the bucket |
| `HBR` | HBR | Hedge benefit ratio |
| `WeightedLong`, `WeightedShort` | Weighted long, Weighted short | Σ RW × net long, Σ RW × net short |
| `DRC` | DRC | Bucket charge |

See [Default Risk Charge](Default-Risk-Charge).

---

## 📋 Log

Every run writes rows with five columns: `Level`, `Source`, `Message`, `Row` and
`Reference`. `ERROR` is red and `WARN` amber in the `Level` column. For a
rejected input row, `Row` is its sheet row and `Reference` its `ID`, left blank
when the row has none; for a finding about an obligor, `Reference` is the
obligor; for a key that a parameter table repeats, it is the key. The messages
and the `Source` text are unchanged, so a filter on them keeps working. The rows
are:

- `INFO` lines open and close the run (`K-FRTB-ASA 0.2.0-prototype started`,
  `Finished with n error(s) and m warning(s)`);
- `ERROR` lines name a rejected input row (`In_Delta row 12`) or the reason
  the run stopped;
- `WARN` lines flag something that was accepted.

### Rejected input rows (the run continues)

| Message | Sheets | Fix |
| --- | --- | --- |
| `Risk class CSR_SEC_NCTP is not implemented in this prototype; row skipped` (also `CSR_SEC_CTP`) | `In_Delta`, `In_Vega`, `In_Curvature` | Not supported: see [Open Items](Open-Items-and-Limitations) |
| `Unknown risk class '…'; row skipped` | idem | Use `GIRR`, `CSR_NS`, `EQ`, `COM`, `FX` |
| `Invalid bucket '…' for …; row skipped` | idem | A three-letter currency, or a bucket number of the `P_*` sheet |
| `FX bucket equals the reporting currency …; row skipped` | idem | FX risk is against the reporting currency: remove the row |
| `Sensitivity is not numeric; row skipped`, `Tenor is not numeric; row skipped` | `In_Delta` | A numeric cell or dot-decimal text |
| `GIRR tenor … is not a regulatory vertex`, `CSR tenor …`, `Commodity tenor …` | `In_Delta` | A vertex of `P_General` |
| `GIRR sub-type must be YIELD, INFLATION or XCCY`, `CSR sub-type must be BOND or CDS`, `Equity sub-type must be SPOT or REPO` | `In_Delta` | One of the listed codes, or blank for the default |
| `Qualifier (curve, issuer or commodity) is required; row skipped` | `In_Delta` | Enter the curve, issuer or commodity |
| `Vega sensitivity is not numeric`, `Option or underlying maturity is not numeric`, `Option maturity … is not a regulatory vertex`, `GIRR underlying maturity … is not a regulatory vertex` | `In_Vega` | 0.5, 1, 3, 5 or 10 years |
| `Qualifier (issuer or commodity) is required; row skipped` | `In_Vega`, `In_Curvature` | Enter the issuer or commodity |
| `CVR up and CVR down must both be numeric; row skipped` | `In_Curvature` | Both CVRs |
| `RefReportingCcy must be TRUE, FALSE or blank; row skipped` | `In_Curvature` | `TRUE`, `FALSE` or blank; aliases such as `YES` or `1` are rejected from #176, on the milestone 3 branch. In a workbook built before #144, the comment may sit in this column |
| `Obligor is required`, `Invalid DRC bucket '…'`, `Unknown seniority '…'`, `Unknown credit quality '…'` | `In_DRC` | See [Inputs](Inputs#-in_drc) |
| `Notional and market value must be numeric`, `Maturity is not numeric`, `LGD override is not numeric` | `In_DRC` | Numeric cells |
| `Cash equity maturity must be three months or at least one year (MAR22.16); row skipped` | `In_DRC` | 0.25, at least 1, or blank for one year |
| `Obligor … has positions in several buckets (MAR22.22); its positions are skipped` | `In_DRC` | Give all positions of the obligor the same bucket |
| `Unknown RRAO category '…'`, `Gross notional is not numeric`, `Gross notional must be non-negative` | `In_RRAO` | `EXOTIC` or `OTHER`; a non-negative amount |

### Warnings (the value is used)

| Message | Meaning |
| --- | --- |
| `Obligor … has several credit qualities; the worst, …, is used` | The credit quality with the highest risk weight is used (MAR22.24) |
| `Duplicate key ignored in [TAG]: …` | The first value of the key is kept |

### Errors that stop the run

The last `ERROR` line from `RunFRTB` reads `Error <number>: <description>`;
`Results` shows the reason, and no capital is left on any sheet.

| Description | Cause |
| --- | --- |
| `Missing parameter <key> (<sheet>)`, `Invalid numeric parameter <key> (<sheet>)` | A required key/value parameter is missing or not a number |
| `Invalid numeric parameter in [<TAG>] data row <r>, column <c> (<sheet>): <value>` | A blank or non-numeric value in a parameter table |
| `Table [<TAG>] not found on sheet <sheet>` | A tag heading was changed or deleted |
| `Blank key in [<TAG>] data row <r> (<sheet>)`, `Blank data row in [<TAG>] …` | A gap or a blank key inside a parameter table |
| `Missing list …`, `Blank entry in …`, `Invalid number '…' in …` | A `P_General` vertex list is empty or has a bad entry |
| `Sheet not found: <sheet>` | A managed sheet was renamed or deleted: rebuild from the template |

See [Troubleshooting](Troubleshooting).

---

## 🔗 Related

- [Inputs](Inputs) · [Troubleshooting](Troubleshooting) · [Worked Examples](Worked-Examples) · [Home](Home)
- Repository: [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#sheets) · [`M_Main`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/M_Main.bas) · [`CORE_SBM`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/CORE_SBM.bas) · [`CORE_DRC`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/CORE_DRC.bas)
