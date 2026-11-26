# 🚀 Getting Started

<p align="center">

![Section](https://img.shields.io/badge/Section-Workbook-217346?style=flat-square)
![Host](https://img.shields.io/badge/Host-Windows_desktop_Excel-217346?style=flat-square)
![Checks](https://img.shields.io/badge/Checks-Linux_%2B_LibreOffice-0969da?style=flat-square)
![Excel evidence](https://img.shields.io/badge/Excel_evidence-pending-6E7781?style=flat-square)

</p>

> 📌 **Guide, not policy.** [INSTALLATION.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/INSTALLATION.md) and the [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md) govern; where this page differs, the repository wins.

From a clone of the repository to a first run of the workbook. There is no
released workbook yet: you build it from the template and the VBA source.

> [!WARNING]
> The [Excel record](https://github.com/danielep71/K-FRTB-ASA/blob/4a3b97412e7a3b7f4c80b736d239a88377f851d5/docs/evidence/2026-10-31-excel-run-323260b.md) covers candidate `323260b` on `release/v0.3.0`,
> on one Windows/Excel host. It does not validate an arbitrary checkout,
> synchronization, other hosts or the remaining manual cases. See
> [Validation Approach](Validation-Approach); report findings in an
> [issue](https://github.com/danielep71/K-FRTB-ASA/issues).

---

## 🧰 What you need

| Task | Host | Requirements |
| --- | --- | --- |
| Build and use the workbook | Windows | Desktop Excel; PowerShell; **Trust access to the VBA project object model** enabled for the build and the sync scripts |
| Run the checks and the reconciliation | Linux (or any host with LibreOffice) | Python 3.12 or newer, LibreOffice Calc with the Python UNO bridge (`python3-uno`), the packages of `tests/requirements.txt` and `.github/requirements.txt`; PowerShell 7 for the sync-script tests |
| Repository maintenance checks | Any | Git, Node.js with built-in fetch, Python 3.12 or newer and `.github/requirements.txt` |

The workbook needs no add-in, COM component, DLL or extra VBA reference.

---

## 1️⃣ Clone and check

Work integrates on `release/v0.3.0`; `main` is the stable default
([governance](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/GOVERNANCE.md)).

```sh
git clone https://github.com/danielep71/K-FRTB-ASA.git
cd K-FRTB-ASA
python3 tools/vba_lint.py
```

Use a clone, not **Download ZIP**: a clone checks the VBA out with the CRLF
line endings the VBA editor expects, and the Git-produced archives leave out
the repository-control files.

To run the full test suite on Linux:

```sh
python3 -m pip install -r tests/requirements.txt -r .github/requirements.txt
python3 tools/vba_lint.py
REQUIRE_LIBREOFFICE=1 python3 -m pytest -v tests
```

Without LibreOffice the reconciliation tests are skipped, unless
`REQUIRE_LIBREOFFICE=1` is set. See [Test Catalogue](Test-Catalogue).

---

## 2️⃣ Build the workbook (Windows, Excel)

1. In Excel, enable **File → Options → Trust Center → Trust Center Settings →
   Macro Settings → Trust access to the VBA project object model**.
2. From the repository root, in PowerShell:

   ```powershell
   powershell -ExecutionPolicy Bypass -File tools\Build-Workbook.ps1 -RunTests
   ```

   The script opens a copy of `src\workbook\FRTB_Template.xlsx`, imports the
   modules of `src\modules` and `tests\modules`, runs `FinishWorkbook` (sheet
   buttons and saved view settings), the calculation and the regression
   test, and saves `dist\K-FRTB-ASA.xlsm`.
3. Open `dist\K-FRTB-ASA.xlsm` and run **Debug → Compile VBAProject** in the
   VBA editor (**Alt+F11**).

| Option | Effect |
| --- | --- |
| `-RunTests` | Runs the calculation and the regression test after the build |
| `-Production` | Leaves out the test modules |
| `-FromSource` | Builds every sheet from the modules (`BuildWorkbook`) instead of the template |
| `-Template` | Saves a source-built, macro-free template as `dist\FRTB_Template.xlsx`, for comparison with the committed one |
| `-Force` | Overwrites an existing file |

Without a PowerShell prompt, double-click `tools\Build-Workbook.cmd`: it
asks for a production or a development workbook and whether to overwrite.

**Manual alternative:** open a copy of `src\workbook\FRTB_Template.xlsx`,
import every `.bas` file of `src\modules` and `tests\modules` with **File →
Import File** in the VBA editor, run `FinishWorkbook` (Alt+F8), then save as
`.xlsm`.

---

## 3️⃣ First run

The workbook ships with the synthetic [sample portfolio](Worked-Examples#-the-sample-portfolio).

1. Open the workbook and click **Enable Content**. If Excel shows that
   macros are blocked, close the file, open its **Properties**, tick
   **Unblock** and reopen it.
2. The workbook opens on `Home`, which says what it does and lists every sheet;
   the bar in column A of every sheet links to them. On **Control**, click
   **Run FRTB-SA**. A message shows the total capital and the number of errors
   and warnings; Results, the `Out_*` sheets and Log are rewritten.
3. Click **Run regression test**. `Test_Expected` compares 52 results with
   the values of the independent reference and shows PASS or FAIL per item,
   with the area, description and source of each.

The sheets and the workbook structure are protected **without a password**; only
the cream cells accept typing. To change something else, use **Review →
Unprotect Sheet** (see [Workbook Guide](Workbook-Guide#-protection)).

With the defaults, the total capital requirement is **3,877,793** (see
[Worked Examples](Worked-Examples#-the-totals)).

---

## 4️⃣ Enter your own data

1. Set the reporting currency and the discretions on `Control`
   ([Inputs](Inputs#-control)).
2. Replace the sample rows on `In_Delta`, `In_Vega`, `In_Curvature`,
   `In_DRC` and `In_RRAO` with synthetic or authorized data. Every amount is
   in the reporting currency.
3. Run **Run FRTB-SA** and read `Log` first: every rejected row is listed
   with the reason, and the error count is on `Results`.

The regression test applies only to the sample portfolio with the default
parameters and settings. To return to it, run `LoadSampleData` and
`ResetParameters`.

> [!CAUTION]
> Never commit or post client portfolios, counterparty identifiers,
> confidential positions or credentials. The repository and its history are
> public.

---

## 🔄 Updating the VBA of an existing workbook

When only the VBA changed, update the workbook instead of building a new one.
Close it in Excel first.

| From | Do | Imports |
| --- | --- | --- |
| The repository checkout | Drag the `.xlsm` onto `tools\Sync-FRTB-VBA.cmd` | **P**roduction: `src\modules`; **D**evelopment: also `tests\modules` |
| A downloads folder | Drag the `.xlsm` onto `tools\Sync-FRTB-VBA-Downloads.cmd` | Only the modules found there, identified by `Attribute VB_Name` |

The script saves a copy beside the workbook first and keeps it if the
synchronization fails; it stops without saving if the sheet structure
changes. It exits with 0 on success, 1 on failure and 2 when cancelled. A
template change needs a new build: a synchronization changes the VBA only.
After a synchronization, run **Debug → Compile VBAProject** and, in a
development workbook, the regression test.

See the [workbook guide](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#updating-an-existing-workbook)
for the PowerShell options (`-WorkbookPath`, `-Mode`, `-SourceDir`, `-Force`,
`-NoBackup`, `-Visible`).

---

## 🔗 Related

- [Workbook Guide](Workbook-Guide) · [Inputs](Inputs) · [Troubleshooting](Troubleshooting) · [Home](Home)
- Repository: [INSTALLATION.md](https://github.com/danielep71/K-FRTB-ASA/blob/main/INSTALLATION.md) · [workbook guide, building](https://github.com/danielep71/K-FRTB-ASA/blob/main/docs/workbook-guide.md#building-the-workbook-windows-excel) · [README, quick start](https://github.com/danielep71/K-FRTB-ASA/blob/main/README.md#quick-start)
