# ⚙️ How It Works

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Source](https://img.shields.io/badge/Source-exported_VBA_modules-0969da?style=flat-square)
![Template](https://img.shields.io/badge/Template-macro--free_XLSX-217346?style=flat-square)
![Modules](https://img.shields.io/badge/Modules-9_%2B_2_test-0969da?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#source-of-truth) and the [repository structure](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/REPOSITORY_STRUCTURE.md) govern; where this page differs, the repository wins.

How a run flows through the modules, which module owns what, and how the
template, the modules and the built workbook relate.

---

## 🔄 The run

```text
Control + P_*  ──►  load settings and parameters
In_Delta       ──►  validate, net per risk factor ──► WS = RW x s ──► Kb, Sb ──► across buckets ─┐
In_Vega        ──►  validate, net per risk factor ──► WS = RW x s ──► Kb, Sb ──► across buckets ─┼─► SBM per scenario
In_Curvature   ──►  validate, net per risk factor ──► CVR up/down ──► Kb, Sb ──► across buckets ─┘
In_DRC         ──►  JTD, maturity scaling, seniority netting ──► HBR ──► DRC per bucket
In_RRAO        ──►  gross notional x RW
                    ──►  Results, Out_Summary, Out_RiskClass, Out_Buckets, Out_DRC, Log
```

`RunFRTB` (the **Run FRTB-SA** button) calls one routine that:

1. saves the screen-updating and calculation settings;
2. clears every output sheet (**no earlier results survive a failure**) and
   resets the log;
3. loads the settings and every parameter table (`LoadAllParameters`); a
   missing or invalid parameter raises an error here;
4. runs the SBM, the DRC and the RRAO in turn;
5. writes `Out_Summary` and `Results`;
6. on an error, logs `Error <number>: <description>`, clears the output
   sheets again and writes the reason on `Results`;
7. restores the saved settings.

`RunFRTB_Silent` runs the same routine without message boxes, for the build
script and the tests.

---

## 🧩 Modules

| Module | Responsibility |
| --- | --- |
| `CORE_Config` | Product name, sheet names, layout, palette, risk class codes, components, scenarios |
| `CORE_Util` | Sheet access, tagged parameter tables, conversions and the numeric-text parser, table formatting, output placeholders, run log |
| `CORE_Params` | Control settings and `P_*` parameters; risk weight and correlation accessors |
| `CORE_SBM` | Delta, vega and curvature: validation, netting, bucket and cross-bucket aggregation |
| `CORE_DRC` | Default risk charge for non-securitizations |
| `CORE_RRAO` | Residual risk add-on |
| `M_Main` | `RunFRTB`, `RunFRTB_Silent`, `ClearOutputs`; Results and Out_Summary |
| `M_Setup` | `BuildWorkbook`, `FinishWorkbook`, `ResetParameters`, `LoadSampleData`; the default parameters, the sample portfolio and the expected values |
| `M_Dev` | `Dev_ExportModules`: exports the modules back to their folders |
| `TEST_Regression` | `Test_RunRegression`, `Test_RunRegression_Silent` |
| `TEST_Numeric` | `Test_NumericContracts_Silent`: numeric validation and conversion contracts |

`CORE_` modules are the engine and declare `Option Private Module`; `M_`
modules are the workbook macros; `TEST_` modules live in `tests/modules` and
are imported into development builds only. Every module opens with a banner:
purpose, public surface, dependencies, state ownership, error policy and
compatibility. `tools/vba_lint.py` checks the banners, the prefixes,
`Option Explicit`, undeclared identifiers and cross-module use of private
procedures.

The VBA uses only the default references: no add-in, COM component, DLL or
extra library. The same code runs in Excel and, for the tests, in
LibreOffice Calc with VBA support.

---

## 🧱 Source of truth

```text
src/modules/*.bas  ──►  tools/build_template.py  ──►  src/workbook/FRTB_Template.xlsx   (committed, macro-free)
                                                         │
                                         tools/Build-Workbook.ps1 (Excel)
                                                         ▼
                                     dist/K-FRTB-ASA.xlsm   (build output, not committed)
```

- **The exported VBA modules are the source of truth.**
- **The template** holds the sheets, styles, default parameters, sample
  portfolio and expected results that `M_Setup.BuildWorkbook` produces,
  without a VBA project, buttons or personal document properties. It is
  generated, never edited by hand: `python3 tools/build_template.py` rebuilds
  it headless in LibreOffice, and `tools/update_expected.py` rebuilds it when
  the expected values change. A test fails when the committed template
  differs from a fresh build.
- **The workbook** `dist\K-FRTB-ASA.xlsm` is built from the template plus the
  modules, and `/dist/` is ignored: no macro-enabled workbook is committed.

So every line of calculation code and every default parameter is
reviewable as text in a pull request.

### 🔁 Changing the VBA

1. Edit the modules in the VBA editor of a development build.
2. Run `Dev_ExportModules` to write them back to `src\modules` and
   `tests\modules`. It finds the folders only when the workbook sits in the
   repository root or in `dist\`.
3. Run the checks of the [Test Catalogue](Test-Catalogue). If the sample,
   parameters or engine logic changed, regenerate the expected values with
   `python3 tools/update_expected.py` (which also rebuilds the template) and
   review the diff. A layout change needs `python3 tools/build_template.py`.

### 🔍 Verifying the round trip

The round trip shows that a workbook holds exactly the source of one commit
(#30):

1. `tools\Export-FRTB-VBA.ps1` opens the workbook read-only, with macros
   disabled, exports every component and writes `export-manifest.json` with
   the SHA-256 of the workbook and of every file.
2. `python3 tools/compare_vba_export.py --export <dir> --mode development
   --candidate-sha <commit> --workbook <xlsm>` compares the export with the
   source **read from Git at that commit** and ends with `RESULT=PASS` or
   `RESULT=FAIL`.

Line endings, trailing blank lines and the letter case of code outside
strings and comments are ignored, because the VBA editor re-cases
identifiers on import. Neither tool has run on a real Excel export yet (see
[Validation Approach](Validation-Approach)).

---

## 🗂️ Repository layout

| Path | Content |
| --- | --- |
| `src/modules/` | Engine (`CORE_*`) and workbook macros (`M_*`) |
| `src/workbook/` | The macro-free template `FRTB_Template.xlsx` |
| `tests/modules/` | VBA test modules (`TEST_*`) |
| `tests/*.py` | Independent reference, reconciliation and tooling tests |
| `tools/` | Build and sync scripts with their launchers, template builder, LibreOffice runner, VBA lint, expected-value generator, export comparison, evidence validator, diagram generator |
| `docs/` | Methodology, workbook guide, validation, evidence policy, governance, diagrams |

---

## 🔗 Related

- [Getting Started](Getting-Started) · [Test Catalogue](Test-Catalogue) · [Validation Approach](Validation-Approach) · [Home](Home)
- Repository: [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md) · [repository structure](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/REPOSITORY_STRUCTURE.md) · [src/README.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/README.md) · [tools/README.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/tools/README.md)
