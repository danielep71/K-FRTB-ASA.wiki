# ✅ Validation Approach

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Reconciliation](https://img.shields.io/badge/Reconciliation-LibreOffice_vs_reference-2ea44f?style=flat-square)
![Excel evidence](https://img.shields.io/badge/Excel_evidence-pending_(%2328)-6E7781?style=flat-square)
![Regulatory use](https://img.shields.io/badge/Regulatory_use-not_validated-B60205?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [validation record](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/validation.md), [EXCEL_EVIDENCE.md](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/EXCEL_EVIDENCE.md) and the [source and validation policy](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/SCOPE.md#source-and-validation-policy) govern; where this page differs, the repository wins.

What kind of evidence K-FRTB-SA has, what each kind establishes, what is
explicitly not validated, and how a desktop Excel run is recorded. **Treat
every result as unvalidated for regulatory use.**

---

## 🧭 Principles

From the [source and validation policy](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/SCOPE.md#source-and-validation-policy):

- Expected results come from published examples or a **separately derived
  calculation** with documented independence. The implementation under test
  never produces its own expected value.
- Intermediate checks, units, tolerances, edge cases, rejected inputs and
  provenance are defined before a benchmark is said to pass.
- Execution evidence is tied to the **exact reviewed source**: one commit.
- Static checks, runtime execution, independent numerical comparison and
  methodology review are kept apart; a passing workflow does not establish
  correct capital.

---

## 🧪 Evidence classes

| Class | What K-FRTB-SA has | Establishes | Does not establish |
| --- | --- | --- | --- |
| **Static** | VBA lint; template freshness; parameter spot check against `tests/regulatory_defaults.py` | Well-formed source; parameters equal an independently typed list of the BIS values | Compilation or behavior in Excel |
| **Runtime (LibreOffice)** | The VBA executed headless in LibreOffice Calc with VBA support | The modules run; invalid rows are logged; failures clear the outputs | Excel behavior |
| **Independent numerical comparison** | A Python reference written separately from the VBA, and hand-calculated cases | The VBA reproduces every output of the reference on the sample, the variant and empty inputs | That the shared reading of MAR21–MAR23 is right |
| **Methodology review** | The BIS check of 2026-10-17 | The parameters and rules match the BIS text as transcribed | The interpretation decisions of #29, taken by the owner, not reviewed independently; a review independent of the implementer |
| **Runtime (Excel)** | **None yet** (#28) | — | — |

The checks behind each class are on [Test Catalogue](Test-Catalogue).

---

<a id="-what-is-not-validated"></a>

## ⚠️ What is not validated

| Item | State |
| --- | --- |
| **Excel compilation and runtime** | No check runs Excel. LibreOffice's VBA support is not Excel's, and the lint is a heuristic, not a compiler. No Excel evidence record exists yet (#28) |
| **Build and sync scripts** | `tools/Build-Workbook.ps1` and `tools/Sync-FRTB-VBA.ps1`, and their `.cmd` launchers, have not run in Excel. The sync script's file selection, name checks, line-ending conversion and module sets are tested offline in PowerShell 7; the Excel import, backup and save are untested |
| **Excel round trip** (#30) | `tools/Export-FRTB-VBA.ps1` has not run in Excel; `tools/compare_vba_export.py` is tested only on synthetic exports |
| **Excel-only presentation** | Buttons, autofilters, frozen panes, tab colors and conditional styling were checked only as LibreOffice renders them; `Dev_ExportModules` and the message boxes were not run |
| **Regulatory correctness** | The reference and the VBA share the same reading of MAR21–MAR23, so their agreement does not prove that reading right; the interpretations decided in #29 are the owner's readings, not an independent confirmation |
| **Real portfolios and performance** | Only the synthetic sample and small cases have run; the engine uses simple loops and has not been timed on large inputs |

---

## 🪟 The Excel evidence record

A desktop Excel run is recorded so that it can be tied to one commit and
checked offline (#82). Execution is **manual**: an operator runs Excel
interactively on Windows.

### What a record binds

| Item | Bound to |
| --- | --- |
| Candidate | The full 40-character commit SHA; every build, manual and comparison log must name it |
| Sources | Every module of `src/modules` and `tests/modules`, and the template, at that commit, with the SHA-256 of the bytes stored in Git |
| Policy | `.github/excel-evidence-policy.json` at that commit: repository, required references, regression item count, ordered stages |
| Environment | Excel version, build and bitness; Windows version and architecture; decimal and list separators; references; macro policy and VBA-project access as found; any Trust Center change |
| Logs | The SHA-256 of each cited log |

### Stages

| Stage | Depends on | A pass needs |
| --- | --- | --- |
| `build_development` | — | The `CANDIDATE=` line and the `Saved …` line of the build |
| `compile_development` | `build_development` | **Debug → Compile VBAProject** with no error |
| `regression` | `compile_development` | `Regression test: Result: PASS (52 items)` |
| `round_trip_development` | `build_development` | `compare_vba_export.py`: `RESULT=PASS`, `binding=VERIFIED`, development mode |
| `build_production` | — | As for the development build |
| `compile_production` | `build_production` | As for the development compile |
| `round_trip_production` | `build_production` | As for the development round trip, production mode |

The validator `tools/check_excel_evidence.py` never runs Excel. It checks
that a record is complete and consistent, that its sources are the ones in
Git at the candidate commit, and that its logs say what the record says. It
cannot prove what a person did: a `NOT_RUN` or `UNAVAILABLE` stage, a
LibreOffice run, a static check or a synthetic bundle is **never** an Excel
pass. A failing log is kept as it is, never replaced by a later passing run.

The full procedure, the record template and the validator commands are in
[EXCEL_EVIDENCE.md](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/EXCEL_EVIDENCE.md).

---

## 🗺️ Toward a certified release

The [roadmap](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/ROADMAP.md)
adds evidence milestone by milestone: an approved requirement-to-test matrix,
independently derived expected values for every included requirement, a
validation by someone other than the implementer, operational hardening on
the supported Excel environments, and a frozen release candidate with its
certification dossier. Every milestone names its own Excel evidence, which
only a Windows desktop Excel host can produce.

---

## 🔗 Related

- [Test Catalogue](Test-Catalogue) · [Regulatory Basis](Regulatory-Basis) · [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
- Repository: [validation](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/validation.md) · [Excel evidence](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/EXCEL_EVIDENCE.md) · [scope, source policy](https://github.com/danielep71/K-FRTB-SA/blob/main/docs/SCOPE.md#source-and-validation-policy) · [issue #28](https://github.com/danielep71/K-FRTB-SA/issues/28)
