# ✅ Validation Approach

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Reconciliation](https://img.shields.io/badge/Reconciliation-LibreOffice_vs_reference-2ea44f?style=flat-square)
![Excel evidence](https://img.shields.io/badge/Excel_evidence-partial_(%2328)-217346?style=flat-square)
![Regulatory use](https://img.shields.io/badge/Regulatory_use-not_validated-B60205?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [validation record](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/validation.md), [EXCEL_EVIDENCE.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/EXCEL_EVIDENCE.md) and the [source and validation policy](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/SCOPE.md#source-and-validation-policy) govern; where this page differs, the repository wins.

What kind of evidence K-FRTB-ASA has, what each kind establishes, what is
explicitly not validated, and how a desktop Excel run is recorded. **Treat
every result as unvalidated for regulatory use.**

---

## 🧭 Principles

From the [source and validation policy](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/SCOPE.md#source-and-validation-policy):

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

| Class | What K-FRTB-ASA has | Establishes | Does not establish |
| --- | --- | --- | --- |
| **Static** | VBA lint; template freshness; parameter spot check against `tests/regulatory_defaults.py` | Well-formed source; parameters equal an independently typed list of the BIS values | Compilation or behavior in Excel |
| **Runtime (LibreOffice)** | The VBA executed headless in LibreOffice Calc with VBA support | The modules run; invalid rows are logged; failures clear the outputs | Excel behavior |
| **Independent numerical comparison** | A Python reference written separately from the VBA, and hand-calculated cases | The VBA reproduces every output of the reference on the sample, the variant and empty inputs | That the shared reading of MAR21–MAR23 is right |
| **Methodology review** | The BIS check of 2026-10-17 | The parameters and rules match the BIS text as transcribed | The interpretation decisions of #29, which are mine, not reviewed independently; a review independent of the implementer |
| **Runtime (Excel)** | [Excel record](https://github.com/danielep71/K-FRTB-ASA/blob/4a3b97412e7a3b7f4c80b736d239a88377f851d5/docs/evidence/2026-10-31-excel-run-323260b.md): candidate `323260bb38116cd64c616e7acd73af7d8bdc9482`, Windows 11 Enterprise 25H2, Excel 16.0.20430.20180 64-bit, decimal comma/list semicolon | Both template-based builds, both compiles, regression 52/52 and both round trips; limited manual checks | Other commits, hosts, synchronization, the invalid-row variant, typed decimal text or regulatory correctness |

The checks behind each class are on [Test Catalogue](Test-Catalogue).

---

<a id="-what-is-not-validated"></a>

## ⚠️ What is not validated

| Item | State |
| --- | --- |
| **Excel compilation and runtime** | Recorded only for `323260b` on the named host. The raw bundle remains private; the published record supplies its digests and the operator's report. This documentation update did not rerun Excel or validate the private bundle. Later source/template changes need applicable checks repeated (#28) |
| **Build and sync scripts** | Template-based development/production builds ran at `323260b`. `-FromSource`, `-Template` and the build Trust Center error path remain open. Synchronization, its Windows launchers, backup/failure behavior and preserved settings/structure remain unverified (#72) |
| **Excel round trip** (#30) | Both modes passed at `323260b`, with 0 differences and verified workbook binding, according to the recorded host run; #30/#79 are closed. This does not establish a round trip for another candidate |
| **Excel-only presentation** | Five sheets were inspected in the first run. Autofilters, the formatting of every sheet, including the panes and Control widths changed by #203 (#206), and the full failed-run output state (#85) remain open. The recorded screenshots predate #203 |
| **Regulatory correctness** | The reference and the VBA share the same reading of MAR21–MAR23, so their agreement does not prove that reading right; the interpretations decided in #29 are my readings, not an independent confirmation |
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
[EXCEL_EVIDENCE.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/EXCEL_EVIDENCE.md).

---

## 🗺️ Toward a certified release

The [roadmap](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/ROADMAP.md)
adds evidence milestone by milestone: an approved requirement-to-test matrix,
independently derived expected values for every included requirement, a
validation by someone other than the implementer, operational hardening on
the supported Excel environments, and a frozen release candidate with its
certification dossier. Every milestone names its own Excel evidence, which
only a Windows desktop Excel host can produce.

---

## 🔗 Related

- [Test Catalogue](Test-Catalogue) · [Regulatory Basis](Regulatory-Basis) · [Open Items and Limitations](Open-Items-and-Limitations) · [Home](Home)
- Repository: [validation](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/validation.md) · [Excel evidence](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/EXCEL_EVIDENCE.md) · [scope, source policy](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/SCOPE.md#source-and-validation-policy) · [issue #28](https://github.com/danielep71/K-FRTB-ASA/issues/28)
