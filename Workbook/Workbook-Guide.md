# 🗺️ Workbook Guide

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Sheets](https://img.shields.io/badge/Sheets-23-217346?style=flat-square)
![Inputs](https://img.shields.io/badge/Input_sheets-5-0969da?style=flat-square)
![Parameters](https://img.shields.io/badge/Parameter_sheets-8-0969da?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#sheets) and the [template](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/workbook/FRTB_Template.xlsx) govern; where this page differs, the repository wins.

The 23 sheets of the workbook, what each is for, the navigation bar, the
protection, the buttons and the layout conventions shared by every sheet.

<p align="center">
  <img width="100%"
       alt="K-FRTB-ASA: total capital of the sample portfolio, SBM by correlation scenario and by risk class"
       src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/main/docs/assets/FRTB_social_preview.png">
</p>

---

## 🎨 Layout conventions

Every sheet carries the same frame:

- the product name in gold on a black bar;
- the sheet title in white on a blue bar;
- an italic grey subtitle;
- tables starting in column C;
- the navigation bar in column A, with a link to every sheet.

| Element | Color | Meaning |
| --- | --- | --- |
| Table header | Navy `1F3864` | The same on every sheet |
| Input cell | Cream `FFF2CC` | Meant to be edited |
| PASS / FAIL | Green `E2EFDA` / red `FFC7CE` | Regression results |

Every cell is Aptos and vertically centered, also after a run or
**Clear outputs**, and gridlines are hidden. Input amounts show two decimals
(`5.000.000,00`), and tenors and maturities in years one to three decimals
(`0,5`, `10,0`). Tabs, frozen panes and hidden
gridlines are saved in the XLSX, so they hold before any macro runs. Pages
print A4 landscape, one page wide, with repeated heading rows. The palette is
defined once, in `CORE_Config`.

---

## 🗂️ The sheets

| Tab | Sheet | Content |
| --- | --- | --- |
| 🟦 Navy | `Home` | The start sheet, where the workbook opens: what it does, the steps of a run and every sheet with its role and a link |
| 🟦 Navy | `README` | How to use, input conventions, sheet map; the last sheet |
| 🟨 Gold | `Control` | Run settings (`[SETTINGS]`) and the buttons **Run FRTB-SA**, **Clear outputs** and **Run regression test** |
| 🟨 Gold | `In_Delta` | Delta sensitivities |
| 🟨 Gold | `In_Vega` | Vega sensitivities (vega × implied volatility) |
| 🟨 Gold | `In_Curvature` | CVR+ and CVR− per risk factor |
| 🟨 Gold | `In_DRC` | Positions for the default risk charge |
| 🟨 Gold | `In_RRAO` | Gross notionals with residual risks |
| 🟨 Gold | `P_General` | Correlation scenarios, vega parameters, liquidity horizons, vertices |
| 🟨 Gold | `P_GIRR`, `P_CSR`, `P_EQ`, `P_COM`, `P_FX` | Buckets, risk weights and correlations of each risk class |
| 🟨 Gold | `P_DRC`, `P_RRAO` | DRC risk weights, seniority, LGD, maturity scaling and buckets; RRAO risk weights |
| 🔷 Blue | `Results` | Capital by risk class, component and scenario; SBM, DRC, RRAO and total; run note; a **Run FRTB-SA** button |
| 🔷 Blue | `Out_Summary` | Key/value results read by the tests and automation |
| 🔷 Blue | `Out_RiskClass` | Capital per risk class, component and scenario; `AltSbUsed` |
| 🔷 Blue | `Out_Buckets` | `Kb`, `Sb`, risk factor count and notes per bucket |
| 🔷 Blue | `Out_DRC` | Net long and short per obligor; HBR and charge per bucket |
| 🔷 Blue | `Log` | Every rejected input row with the reason, warnings and the run status; `Row` and `Reference` name the sheet row and its ID |
| 🟩 Green | `Test_Expected` | Expected sample results, actual values and PASS/FAIL per item, with the area, description, source and source status of each |

The column layouts are on [Inputs](Inputs) and
[Outputs and Log](Outputs-and-Log).

---

## 🧭 The navigation bar

The workbook opens on `Home`, which lists every sheet once with its role and a
link to it. On every sheet, column A (22 wide, black) holds a bar of dark
entries grouped under INPUTS, PARAMETERS, OUTPUTS, TESTS & REFERENCE and START,
which ends the bar. A strip at the left of each entry has the color of the
sheet's tab; the current sheet is the blue entry with white bold text, and the
others are links. The bar is made of shapes, which the macro-free template
cannot hold, so the build adds it in Excel, and a workbook built before the bar
existed has none until you run `AddNavigationBars` from **Alt+F8**.

The command buttons sit in the title bar of the sheet they act on, in the same
dark style: **Run FRTB-SA**, **Clear outputs** and **Run regression test** on
`Control`; **Run FRTB-SA** and **Clear outputs** on `Results`; **Clear outputs**
on `Out_Summary`, `Out_RiskClass`, `Out_Buckets`, `Out_DRC` and `Log`;
**Run regression test** on `Test_Expected`. Load sample data and Reset
parameters have no button, because each overwrites what you typed.

A workbook built with `-Ribbon` also has an **FRTB-ASA** tab with **Run FRTB-SA**,
**Clear outputs**, **Run regression test** and a switch for the bar. It is
optional: the sheet buttons stay, so the workbook works where a policy removes
custom ribbon tabs. See [the repository guide](https://github.com/danielep71/K-FRTB-ASA/blob/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/workbook-guide.md#-navigation) and
[the ribbon contract](https://github.com/danielep71/K-FRTB-ASA/blob/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/ribbon.md).

---

## 🔒 Protection

The sheets and the workbook structure are protected **without a password**, so
that a header, a tag, an output or a sheet name is not overwritten or changed by
accident. It is not a security control: anyone can remove it.

| What | Protection |
| --- | --- |
| Cells in the cream input fill | Unlocked on every sheet: the `Control` settings, the five input sheets and the values of the `P_*` sheets |
| Headers, tags, outputs, `Log`, `Test_Expected`, `Home` and `README` | Locked |
| The five `In_*` sheets | Also allow inserted rows, sorting and the autofilter |
| Workbook structure | Locked: a sheet cannot be added, deleted, renamed or moved |

To change something locked, use **Review → Unprotect Sheet** or **Protect
Workbook**; no password is asked. The commands (**Run FRTB-SA**, **Clear
outputs**, **Run regression test**, Load sample data, Reset parameters, the build
and the sync) lift the protection while they write and put it back afterwards,
also when they fail, so a protected workbook runs without unprotecting anything.
If you protect a sheet or the workbook with a password of your own, a command
stops with a message that names the sheets: remove the password and run again.
See [the repository guide](https://github.com/danielep71/K-FRTB-ASA/blob/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/workbook-guide.md#-protection).

---

## ✅ Data validation and repeated keys

The template checks what you type into a cell: drop-downs for the `TRUE` and
`FALSE` switches, the risk class, the sub-types, the DRC bucket, credit quality
and seniority and the RRAO category; numbers only in the numeric cells; a
warning for a three-letter currency that is not three letters. The run's own
validation stays the authority: a pasted value bypasses a rule, and the run
rejects the same rows with the same messages whatever the rules say.

A key that repeats in the first column of a `Key | Value` table, which the run
ignores with a warning, is highlighted in red where it is typed or pasted. The
keys are locked on a protected sheet, so a repeat shows only after you unprotect
the sheet or paste a block over it. See
[the repository guide](https://github.com/danielep71/K-FRTB-ASA/blob/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/workbook-guide.md#-data-validation).

---

## 📸 Screenshots

Every sheet in desktop Excel after a run of the sample portfolio, with the
navigation bar and the sheets protected, taken by the unattended check of
November 26, 2026 on `6777292`, which passed all 28 checks
([record](https://github.com/danielep71/K-FRTB-ASA/blob/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/evidence/2026-11-26-excel-check-6777292.md)).
Each shows at most the first 60 rows and 26 columns; click one for the full
picture.

| | |
| --- | --- |
| **`Home`** | **`Control`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-home.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-home.png" alt="Home sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-control.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-control.png" alt="Control sheet in Excel" width="400"></a> |
| **`Results`** | **`In_Delta`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-results.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-results.png" alt="Results sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-delta.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-delta.png" alt="In_Delta sheet in Excel" width="400"></a> |
| **`In_Vega`** | **`In_Curvature`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-vega.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-vega.png" alt="In_Vega sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-curvature.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-curvature.png" alt="In_Curvature sheet in Excel" width="400"></a> |
| **`In_DRC`** | **`In_RRAO`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-drc.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-drc.png" alt="In_DRC sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-rrao.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-in-rrao.png" alt="In_RRAO sheet in Excel" width="400"></a> |
| **`Out_Summary`** | **`Out_RiskClass`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-out-summary.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-out-summary.png" alt="Out_Summary sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-out-riskclass.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-out-riskclass.png" alt="Out_RiskClass sheet in Excel" width="400"></a> |
| **`Out_Buckets`** | **`Out_DRC`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-out-buckets.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-out-buckets.png" alt="Out_Buckets sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-out-drc.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-out-drc.png" alt="Out_DRC sheet in Excel" width="400"></a> |
| **`Log`** | **`P_General`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-log.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-log.png" alt="Log sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-general.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-general.png" alt="P_General sheet in Excel" width="400"></a> |
| **`P_GIRR`** | **`P_CSR`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-girr.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-girr.png" alt="P_GIRR sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-csr.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-csr.png" alt="P_CSR sheet in Excel" width="400"></a> |
| **`P_EQ`** | **`P_COM`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-eq.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-eq.png" alt="P_EQ sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-com.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-com.png" alt="P_COM sheet in Excel" width="400"></a> |
| **`P_FX`** | **`P_DRC`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-fx.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-fx.png" alt="P_FX sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-drc.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-drc.png" alt="P_DRC sheet in Excel" width="400"></a> |
| **`P_RRAO`** | **`README`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-rrao.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-p-rrao.png" alt="P_RRAO sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-readme.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-readme.png" alt="README sheet in Excel" width="400"></a> |
| **`Test_Expected`** | |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-test-expected.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/b5dd14c5d5e4d5406cd16cbde7ac88a38fa3b01c/docs/assets/screenshots/check-6777292-test-expected.png" alt="Test_Expected sheet in Excel" width="400"></a> | |

--- | --- |
| **`README`** | **`Control`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-readme.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-readme.png" alt="README sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-control.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-control.png" alt="Control sheet in Excel" width="400"></a> |
| **`Results`** | **`In_Delta`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-results.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-results.png" alt="Results sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-delta.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-delta.png" alt="In_Delta sheet in Excel" width="400"></a> |
| **`In_Vega`** | **`In_Curvature`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-vega.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-vega.png" alt="In_Vega sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-curvature.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-curvature.png" alt="In_Curvature sheet in Excel" width="400"></a> |
| **`In_DRC`** | **`In_RRAO`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-drc.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-drc.png" alt="In_DRC sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-rrao.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-in-rrao.png" alt="In_RRAO sheet in Excel" width="400"></a> |
| **`Out_Summary`** | **`Out_RiskClass`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-out-summary.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-out-summary.png" alt="Out_Summary sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-out-riskclass.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-out-riskclass.png" alt="Out_RiskClass sheet in Excel" width="400"></a> |
| **`Out_Buckets`** | **`Out_DRC`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-out-buckets.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-out-buckets.png" alt="Out_Buckets sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-out-drc.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-out-drc.png" alt="Out_DRC sheet in Excel" width="400"></a> |
| **`Log`** | **`P_General`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-log.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-log.png" alt="Log sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-general.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-general.png" alt="P_General sheet in Excel" width="400"></a> |
| **`P_GIRR`** | **`P_CSR`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-girr.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-girr.png" alt="P_GIRR sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-csr.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-csr.png" alt="P_CSR sheet in Excel" width="400"></a> |
| **`P_EQ`** | **`P_COM`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-eq.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-eq.png" alt="P_EQ sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-com.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-com.png" alt="P_COM sheet in Excel" width="400"></a> |
| **`P_FX`** | **`P_DRC`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-fx.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-fx.png" alt="P_FX sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-drc.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-drc.png" alt="P_DRC sheet in Excel" width="400"></a> |
| **`P_RRAO`** | **`Test_Expected`** |
| <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-rrao.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-p-rrao.png" alt="P_RRAO sheet in Excel" width="400"></a> | <a href="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-test-expected.png"><img src="https://raw.githubusercontent.com/danielep71/K-FRTB-ASA/7b92803f96b56a92b7eca328fe09b0f450debe43/docs/assets/screenshots/check-308cbc6-test-expected.png" alt="Test_Expected sheet in Excel" width="400"></a> |

---

## ▶️ Buttons and macros

| Button or macro | Where | What it does |
| --- | --- | --- |
| **Run FRTB-SA** (`RunFRTB`) | `Control`, `Results` | Clears the outputs, loads the settings and parameters, runs SBM, DRC and RRAO, writes Results, the `Out_*` sheets and Log, and shows the total with the error and warning counts |
| **Clear outputs** (`ClearOutputs`) | `Control`, `Results`, `Out_*`, `Log` | Returns Results, the `Out_*` sheets and Log to their empty state: headers kept, a note in the first data row |
| **Run regression test** (`Test_RunRegression`) | `Control`, `Test_Expected` | Compares the last run with `Test_Expected`. Development builds only: a production build has no test modules |
| `LoadSampleData` | Alt+F8 | Writes the sample portfolio on the input sheets again |
| `ResetParameters` | Alt+F8 | Rewrites every `P_*` sheet with the defaults |
| `Dev_ExportModules` | Alt+F8, development | Writes the modules back to `src\modules` and `tests\modules` of the checkout |

A run always clears the outputs first, and clears them again if it fails:
a failed run shows "Run failed" on `Results` and leaves neither earlier nor
partial capital behind.

---

## 📏 Reading conventions

- Input sheets are read from **row 6** down to the first row whose `ID` and
  second column are both blank. A blank row inside the data ends the table.
- Each input sheet has an autofilter on its header row; the risk class and
  bucket columns are centered.
- `P_*` tables are tagged: a `[TAG]` heading, a header row, the data rows.
  The engine reads by tag, so a table can move, but its keys and columns
  must stay.
- Parameter codes in column C of `Control` and the `P_*` sheets are read by
  the engine: change only the values. On a protected sheet only the cream cells
  accept typing ([Protection](#-protection)).

---

## 🔗 Related

- [Getting Started](Getting-Started) · [Inputs](Inputs) · [Outputs and Log](Outputs-and-Log) · [How It Works](How-It-Works) · [Home](Home)
- Repository: [workbook guide, sheets](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#sheets) · [`M_Setup`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/M_Setup.bas) · [`CORE_Config`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/CORE_Config.bas)
