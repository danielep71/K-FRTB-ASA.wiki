# 🗺️ Workbook Guide

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Sheets](https://img.shields.io/badge/Sheets-22-217346?style=flat-square)
![Inputs](https://img.shields.io/badge/Input_sheets-5-0969da?style=flat-square)
![Parameters](https://img.shields.io/badge/Parameter_sheets-8-0969da?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#sheets) and the [template](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/workbook/FRTB_Template.xlsx) govern; where this page differs, the repository wins.

The 22 sheets of the workbook, what each is for, the buttons and the layout
conventions shared by every sheet.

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
- tables starting in column C.

| Element | Color | Meaning |
| --- | --- | --- |
| Input table header | Navy `1F3864` | You read or fill the table below |
| Input cell | Cream `FFF2CC` | Meant to be edited |
| Output table header | Blue `2E75B6` | Rewritten on every run |
| PASS / FAIL | Green `E2EFDA` / red `FFC7CE` | Regression results |

The font is Aptos and gridlines are hidden. Tabs, frozen panes and hidden
gridlines are saved in the XLSX, so they hold before any macro runs. Pages
print A4 landscape, one page wide, with repeated heading rows. The palette is
defined once, in `CORE_Config`.

---

## 🗂️ The sheets

| Tab | Sheet | Content |
| --- | --- | --- |
| 🟦 Navy | `README` | How to use, input conventions, sheet map |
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
| 🔷 Blue | `Log` | Every rejected input row with the reason, warnings and the run status |
| 🟩 Green | `Test_Expected` | Expected sample results, actual values and PASS/FAIL per item |

The column layouts are on [Inputs](Inputs) and
[Outputs and Log](Outputs-and-Log).

---

## ▶️ Buttons and macros

| Button or macro | Where | What it does |
| --- | --- | --- |
| **Run FRTB-SA** (`RunFRTB`) | `Control`, `Results` | Clears the outputs, loads the settings and parameters, runs SBM, DRC and RRAO, writes Results, the `Out_*` sheets and Log, and shows the total with the error and warning counts |
| **Clear outputs** (`ClearOutputs`) | `Control` | Returns Results, the `Out_*` sheets and Log to their empty state: headers kept, a note in the first data row |
| **Run regression test** (`Test_RunRegression`) | `Control` | Compares the last run with `Test_Expected`. Development builds only: a production build has no test modules |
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
  the engine: change only the values.

---

## 🔗 Related

- [Getting Started](Getting-Started) · [Inputs](Inputs) · [Outputs and Log](Outputs-and-Log) · [How It Works](How-It-Works) · [Home](Home)
- Repository: [workbook guide, sheets](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#sheets) · [`M_Setup`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/M_Setup.bas) · [`CORE_Config`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/CORE_Config.bas)
