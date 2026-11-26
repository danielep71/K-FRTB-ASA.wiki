# 🧪 Test Catalogue

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Suite](https://img.shields.io/badge/pytest-LibreOffice_reconciliation-2ea44f?style=flat-square)
![Regression](https://img.shields.io/badge/In--workbook_regression-52_items-2ea44f?style=flat-square)
![Excel](https://img.shields.io/badge/Excel_runs-one_recorded_host-217346?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [validation record](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/validation.md#automated-checks) and [tests/README.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/tests/README.md) govern; where this page differs, the repository wins.

What each check runs, how, and what it shows. Expected values are derived by
an independent Python reference, **never** copied from the VBA under test.
The sample portfolio and every test case are synthetic, written for the
project.

**On 2026-10-27**, at commit `5c84e8f`, `REQUIRE_LIBREOFFICE=1 python3 -m
pytest tests` with PowerShell 7.4.6 gave 184 passed and 24 subtests passed. The count
changes with the code; the validation record and the pull requests carry the
current figures.

---

## ▶️ Running everything

```sh
python3 -m pip install -r tests/requirements.txt -r .github/requirements.txt
python3 tools/vba_lint.py
REQUIRE_LIBREOFFICE=1 python3 -m pytest -v tests
```

LibreOffice Calc and the Python UNO bridge (`python3-uno`) are needed for the
reconciliation tests. Without them those tests are skipped, unless
`REQUIRE_LIBREOFFICE=1` is set. The PowerShell tests are skipped when `pwsh`
is not installed.

On GitHub, the **Prototype checks** workflow runs the same commands on pull
requests into `main` and `release/**` that change `src/`, `tests/`, `tools/`,
`.github/requirements.txt` or the workflow. The universal **Repository
integrity** check runs on every pull request.

---

## 🗂️ The checks

| Check | Command | What it shows |
| --- | --- | --- |
| VBA static lint | `python3 tools/vba_lint.py` | Module banner, `Option Explicit` and `VB_Name` in every module, `CORE_` / `M_` / `TEST_` names, `Option Private Module` in core, no undeclared identifiers, no duplicate declarations, no cross-module use of private procedures, ASCII-only source |
| Hand-calculated tests | `pytest tests/test_reference.py` | The reference reproduces small examples worked out from MAR21–MAR23 (see below) |
| Parameter spot check | `tests/test_vba_engine.py::test_parameter_sheets_match_regulatory_defaults` | The `P_*` sheets written by `M_Setup` equal an independently typed list in `tests/regulatory_defaults.py` |
| VBA engine reconciliation | `pytest tests/test_vba_engine.py` | The VBA, run headless in LibreOffice, reproduces every `Out_RiskClass`, `Out_Buckets`, `Out_Summary` and `Out_DRC` value of the reference |
| Numeric input contract | `pytest tests/test_numeric_contract.py` | Valid numeric text converts as expected and invalid text is rejected, in the VBA and the reference; a blank or non-numeric required parameter stops the run with its location named and leaves every output sheet empty |
| In-workbook regression | run inside the reconciliation tests | `Test_RunRegression` passes all 52 items |
| Expected values current | `python3 tools/update_expected.py --check` | The values embedded in `M_Setup` equal the reference results for the sample |
| Template current | `python3 tools/build_template.py --check`, `tests/test_template.py` | The committed template equals a fresh build in values and layout, carries no VBA, controls or personal properties, and a build from it passes the regression and reconciles |
| Sync script logic | `pytest tests/test_sync_script.py` | `tools/Sync-FRTB-VBA.ps1` offline in PowerShell 7: module identity, folder and newest-copy selection, CRLF conversion, mode answers, module sets |
| Export comparison logic | `pytest tests/test_compare_vba_export.py` | `tools/compare_vba_export.py` on synthetic exports: exact and re-cased exports pass; changed code, missing or extra modules, document modules with code, a changed workbook fail |
| Excel evidence validator | `pytest tests/test_excel_evidence.py`, `python3 tools/check_excel_evidence.py --check-policy` | The validator accepts a consistent synthetic record and rejects tampered, incomplete or inconsistent ones |
| Repository integrity | `python3 tools/check_repository.py` | Configuration, labels, tracked whitespace and local Markdown targets; maintenance only |

No automated test in this catalogue runs Excel. The separate [Excel record](https://github.com/danielep71/K-FRTB-ASA/blob/4a3b97412e7a3b7f4c80b736d239a88377f851d5/docs/evidence/2026-10-31-excel-run-323260b.md)
records desktop Excel execution at `323260b`; it is manual host evidence,
not the result of these tests.

---

## ✍️ Hand-calculated tests

`tests/test_reference.py` works small examples through the MAR formulas and
checks the reference against them:

| Area | Cases |
| --- | --- |
| Scenarios | The three correlation transforms |
| GIRR | Tenor, curve, inflation and cross-currency basis correlations |
| Aggregation | The alternative `S_b`; other-sector buckets |
| CSR | Cross-bucket correlations: rating and sector factors |
| FX | Specified pairs and their first-order crosses |
| Vega and curvature | Their correlations and risk factors |
| Curvature | Scenario selection and `psi` |
| DRC | JTD, maturity scaling, seniority netting, HBR |
| RRAO | Exotic and other weights |

Each case states its inputs and the formula it works through; the
tolerances are in the tests.

---

## 🔁 The reconciliation runs

`tools/lo_runner.py` inserts the modules of `src/modules` and
`tests/modules` into an empty Calc document (or the template) with
`Option VBASupport 1`, calls a probe function appended to every module
(LibreOffice does not report compile errors otherwise), runs the requested
macros and saves the result as `.xlsx`. The tests then read the outputs and
compare them with the reference.

| Run | Inputs | Checks |
| --- | --- | --- |
| Default | The sample portfolio, default parameters and settings | Every output equals the reference; the log is clean; the alternative `S_b` is exercised; the regression test passes; the layout is the template's |
| Variant | All discretions on, plus invalid rows | Every output equals the reference; **every invalid row is logged**; the discretions change the capital as expected |
| Empty | No inputs | Zero capital |

---

## 🟩 The in-workbook regression

`Test_Expected` holds 52 items: the three SBM scenario totals, the SBM, the
DRC, the RRAO and the total, and the 45 risk class × component × scenario
charges. Each item also has its area (SBM, DRC or RRAO and the risk class), a
description, its source (a MAR paragraph, a hand calculation or the independent
reference) and the status of that source, generated with the expected values by
`tools/update_expected.py`, so a new item cannot lack a row. **Run regression
test** compares the last run with them and writes the actual value, the absolute
difference and PASS or FAIL per item. Agreement with the reference does not
prove the reading of the regulation.

It is meaningful only with the sample data and the default parameters and
settings: run `LoadSampleData`, `ResetParameters` and **Run FRTB-SA** first.
The values are listed on [Worked Examples](Worked-Examples#-the-totals).

---

## 🔗 Related

- [Validation Approach](Validation-Approach) · [Worked Examples](Worked-Examples) · [How It Works](How-It-Works) · [Home](Home)
- Repository: [validation](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/validation.md) · [tests/README.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/tests/README.md) · [independent reference](https://github.com/danielep71/K-FRTB-ASA/blob/main/tests/frtb_reference.py) · [CI](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/CI.md)
