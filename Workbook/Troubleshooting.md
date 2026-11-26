# 🛠️ Troubleshooting

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![First stop](https://img.shields.io/badge/First_stop-the_Log_sheet-0969da?style=flat-square)
![Excel](https://img.shields.io/badge/Excel_behavior-partially_observed-217346?style=flat-square)

</p>

> 📌 **Guide, not policy.** The [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md) governs; where this page differs, the repository wins.

What to do when a run stops, a row is missing from the results, or the build
or the macros do not start. The messages are listed in full on
[Outputs and Log](Outputs-and-Log#-log).

> [!NOTE]
> The [Excel record](https://github.com/danielep71/K-FRTB-ASA/blob/4a3b97412e7a3b7f4c80b736d239a88377f851d5/docs/evidence/2026-10-31-excel-run-323260b.md) covers one Windows/Excel host and candidate `323260b`.
> It includes a failed calculation, but does not exercise every failure path
> or synchronization. The entries below also follow the source and
> documentation; report differences in an
> [issue](https://github.com/danielep71/K-FRTB-ASA/issues).

---

## 🧾 Start with the Log

Every run writes `Log`, and `Results` shows the error and warning counts in
its run note. Read `Log` before the figures:

- an `ERROR` naming an input row means the row was **skipped**: its
  sensitivity or position is not in any figure;
- an `ERROR` from `RunFRTB` means the run **stopped**: no capital is shown;
- a `WARN` means a value was used with an assumption (the worst credit
  quality of an obligor, the first copy of a duplicate key).

---

## 🧮 Results look wrong

| Symptom | Cause | Fix |
| --- | --- | --- |
| A risk class or a bucket is missing | Its rows were rejected | Read the `ERROR` lines for that sheet on `Log` |
| Two rows count as one | They have the same risk factor and were netted (MAR21.4(2)) | Intended; check `RiskFactors` on `Out_Buckets` |
| A sensitivity seems ignored | The data ended earlier: a row with blank `ID` and second column stops the reading | Remove blank rows inside the data |
| Figures shifted after editing the sheet | A column was inserted, deleted or moved: the engine reads by position | Restore the template layout ([Inputs](Inputs)) |
| A discretion seems to have no effect | The value is not read as `TRUE` (a typo falls back to `FALSE` without a warning) | Enter `TRUE` ([Inputs](Inputs#-control)) |
| An FX row is rejected | Its bucket is the reporting currency | FX risk is against the reporting currency: remove it |
| A CSR or equity bucket gives `K_b = sum abs(WS)` | It is an other-sector bucket (CSR 16, equity 11) | Intended (MAR21.56, MAR21.79) |
| `ALT_SB` on `Out_Buckets` | The cross-bucket radicand was negative | Intended (MAR21.4(5)(b)) |
| A DRC obligor is missing from `Out_DRC` | Its positions name different buckets, so all of them were rejected | Give the obligor one bucket |
| A DRC obligor has a worse rating than expected | Its positions differ in credit quality; the worst applies, with a warning | Make the positions of an obligor consistent |
| Curvature rows rejected for `RefReportingCcy` | The flag holds an alias such as `YES`, `Y` or `1`, which #176 (milestone 3 branch) no longer accepts; or the workbook predates #144 and its comments sit in the new flag column | Enter `TRUE`, `FALSE` or leave it blank; for an old workbook, insert the column or rebuild it ([Inputs](Inputs#-in_curvature)) |
| Regression test shows FAIL | The inputs, parameters or settings differ from the sample | Run `LoadSampleData`, `ResetParameters`, then **Run FRTB-SA** and the test |
| A cell does not accept typing | The sheet is protected and the cell is not cream | Only the cream cells are inputs; to change another, use **Review → Unprotect Sheet** (no password) ([Workbook Guide](Workbook-Guide#-protection)) |
| A command stops and names a sheet | You protected that sheet or the workbook with a password of your own | Remove the password and run again |
| A key in a parameter table is red | It repeats a key above it, which the run ignores with a warning | Remove or rename the repeated key |

---

## ⛔ The run stops

`Results` shows `Run failed (see the Log sheet): <reason>`, and every output
sheet is empty.

| Reason on `Log` | Fix |
| --- | --- |
| `Missing parameter …` / `Invalid numeric parameter …` | Enter a number for that key on the sheet named, or run `ResetParameters` |
| `Invalid numeric parameter in [TAG] data row r, column c (sheet): …` | Fix that cell of the parameter table |
| `Blank key in [TAG] …` / `Blank data row in [TAG] …` | Remove the gap or fill the key; blank rows are allowed only between tables |
| `Table [TAG] not found on sheet …` | Restore the tag heading, or run `ResetParameters` |
| `Missing list …` / `Blank entry in …` / `Invalid number '…' in …` | Fix the vertex list on `P_General` (`0.25,0.5,1`, no blank entry or trailing comma) |
| `Sheet not found: …` | A managed sheet was renamed or deleted: build a new workbook from the template |
| `Invalid numeric value; use a numeric cell or dot-decimal text` | A number was entered as text with a comma or other characters: use a numeric cell |

---

## 🔐 Macros and the build

| Symptom | Fix |
| --- | --- |
| Excel says macros are blocked | Close the file, open its **Properties**, tick **Unblock**, reopen and click **Enable Content** |
| The build or sync script cannot access the VBA project | Enable **Trust access to the VBA project object model** (File → Options → Trust Center → Trust Center Settings → Macro Settings) |
| PowerShell refuses to run the script | Use `powershell -ExecutionPolicy Bypass -File tools\Build-Workbook.ps1 …`, or the `.cmd` launcher |
| The build stops because the file exists | Add `-Force`, or answer yes in `Build-Workbook.cmd` |
| Imported modules show strange line breaks | The checkout came from **Download ZIP**: use a Git clone; the sync script converts modules downloaded from GitHub's **Raw** view to CRLF |
| **Run regression test** fails with a missing macro | The workbook is a production build without test modules: build a development workbook |
| `Dev_ExportModules` cannot find the folders | The workbook must sit in the repository root or in `dist\` |
| After a sync the sheets look old | A sync changes only the VBA: a template change needs a new build |

### Sync exit codes

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Failure: the workbook is not saved; the safety copy `<name>.pre-vba-sync.<time>.xlsm` is kept |
| 2 | Cancelled: the workbook is not changed |

---

## 💬 Still stuck

Open an [issue](https://github.com/danielep71/K-FRTB-ASA/issues) with the
commit you built from, the Excel version and the `Log` lines. Use synthetic
data only: never attach a real portfolio. Report a suspected vulnerability
privately, through the
[security policy](https://github.com/danielep71/K-FRTB-ASA/blob/main/SECURITY.md).

---

## 🔗 Related

- [Outputs and Log](Outputs-and-Log) · [Inputs](Inputs) · [Getting Started](Getting-Started) · [Home](Home)
- Repository: [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md) · [`CORE_Util`](https://github.com/danielep71/K-FRTB-ASA/blob/main/src/modules/CORE_Util.bas)
