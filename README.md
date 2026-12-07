<p align="center">
  <img src="assets/flask-2d.svg" width="80" height="80">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/terminal_logo.png" width="90" height="100">
</p>
<h1 align="center">
  Automated dose-response curve analysis using 4-parameter logistic regression
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.4.1-blue" alt="Version 2.4.1"/>
  <img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Platform: Windows"/>
  <img src="https://img.shields.io/badge/readers-Tecan%20%7C%20Cytation%205-8A2BE2" alt="Readers: Tecan | Cytation 5"/>
</p>

---

## Setup

```
IC50 folder/
├── IC50.exe
├── datasets/
│   ├── config.xlsx            (optional; or configuration.xlsx)
│   └── <any name>.xlsx        (plate files; one or more)
├── technician_mics/           (optional; technicians' MIC worksheets)
└── results/                   (created automatically; one folder per run, plus run_log.xlsx)
```

Plate files can have any name and any number of sheets. Tecan and Cytation 5
exports are detected automatically. For S/I/R interpretation and CLSI QC, each sheet name must match a strain code
in the config. The full sheet name is checked first, ignoring capitalization
(e.g. `CY-Str-aga-001-2024`). If it isn't found, simple letter-and-number names
match by their number (e.g. `DN1601` matches `1601`). Other names must match
exactly.

The Breakpoints tool downloads the WHONET breakpoint tables when it runs. On a
computer without internet, put `Breakpoints.txt`, `Antibiotics.txt` and
`Organisms.txt` (from the WHONET AMRIE repository) next to `IC50.exe`.

The QC ranges tool also downloads its tables when it runs and keeps a copy on the
computer for offline use. With no internet and no saved copy, it asks for a
`QC_Ranges.txt` file (also from the WHONET AMRIE repository).

The desktop version (`IC50_app.exe`) has the same features. The tools
(Breakpoints, OD600 scoring workbook, Merge technician MICs, QC ranges) are in
the **Tools** row, and technician MICs are added with the *Add technician MICs
after the run* checkbox and the *Technician MICs* folder. In *Merge technician
MICs*, the worksheets default to the Technician MICs folder, but another folder,
individual files, or a results file outside the Results folder can be chosen.

## Configuration File (Optional)

Enables parent mapping, S/I/R interpretation and CLSI QC. Headers go in the first
row. Sheet and column names are not case-sensitive, column order doesn't matter,
and extra columns are ignored. Missing sheets disable only the features that
depend on them.

| Sheet          | Required columns                                                       |
|----------------|------------------------------------------------------------------------|
| SAR            | Compound, Parent                                                       |
| classification | Code, Bacteria, Classification                                         |
| breakpoints    | Classification, Compound, Susceptible, Intermediate, Resistant; Notes and Guideline (optional) |
| QCCLSI         | Code, Drug, QC Range; Strain and CLSI Code (optional)            |

**Breakpoints** are written CLSI style (`≤ 4`, `8`, `≥ 16`) or EUCAST style
(`≤ 1`, `> 2`, meaning resistant only above 2); use `-` where a category
doesn't apply. Classification and compound names must match across sheets and
plate files. The `breakpoints` sheet can be checked and updated automatically
(see [Breakpoints](#breakpoints)).

A `>` MIC (growth in the top well) is read as at least the next dilution, so
`>16` with R `≥ 32` is Resistant.

**QCCLSI** (optional) lists the CLSI M100 QC range for each QC strain and drug,
one row per pair. Any strain code listed here is treated as a QC strain; add rows
to support new strains or drugs. Drug names must match the plate files.

| Strain                 | Code | CLSI Code | Drug          | QC Range        |
|------------------------|------|-----------|---------------|-----------------|
| Pseudomonas aeruginosa | 1534 | 27853     | Ceftazidime   | 1,2,4           |
| Pseudomonas aeruginosa | 1534 | 27853     | Ciprofloxacin | 0.12,0.25,0.5,1 |

QC ranges can be written as a list (`1,2,4`), a range (`0.25-1`), an upper limit
(`<0.5/95`, `≤0.5`), or a combination drug (`8/152-32/608`, judged on the first
component). Use `N/A` or leave blank where CLSI gives no range. The `QCCLSI`
sheet can be filled and checked automatically (see [CLSI QC Ranges](#clsi-qc-ranges)). Use `N/A` or leave blank where CLSI gives no range.

## Starting Concentrations (Optional)

By default, every row uses the concentrations in the plate header (e.g. 0.125 to
128). If some drugs were run from a lower starting concentration, add a column to
the right of that table:

| <>            | CTRL   | 0.125  | … | 128    |   | Actual Concentration Used |
|---------------|--------|--------|---|--------|---|---------------------------|
| Ceftazidime   | 0.0518 | 0.9872 | … | 0.0845 |   |                           |
| Ciprofloxacin | 0.0563 | 0.4016 | … | 0.0500 |   | 16                        |

- The header should be in the plate's header row and be called `Top conc` or `Starting
  concentration` (equivalent).
- Enter plain numbers (`16`, not `16 ug/mL`). Blank rows use the plate header.
- The column applies only to the table it sits next to; add it to each table
  that needs it.
- The row keeps the same two-fold series, shifted to the new top (16 gives
  0.015625 to 16).

Unrecognized headers or unreadable values are flagged before and after the run.

## TMP/SMX Scoring

TMP/SMX MICs are scored as the first well with at least 80% inhibition. Each
plate's mean E1–H1 value is used as 100% growth, and its mean A1–D1 value is
subtracted as the blank. All other drugs use the MIC threshold.

Recognized names include `TMP/SMX` and `SMX/TMP`, `co-trimoxazole`, ignoring capitalization, spacing, and
punctuation. If the controls are unusable, the MIC threshold is used instead and
an alert is shown. The `MIC_Method` column shows how each MIC was scored.

## Possible Precipitation

Increasing readings after the MIC are flagged as possible precipitation instead
of contamination when at least 3 consecutive wells rise through the highest
concentration. The MIC doesn't change. These wells are left out of the curve fit
when at least 4 other points remain, and they're shown as orange triangles on the
plot. This flag is based on the reading pattern, so review these wells manually.

## Running

Run `IC50.exe` and choose what to do:

| Option | Does |
|--------|------|
| 1 | Analyze plates (default) |
| 2 | [Breakpoints](#breakpoints): check/update `config.xlsx`, or export breakpoints |
| 3 | [OD600 scoring workbook](#od600-scoring-workbook) |
| 4 | Add technician MICs to an existing analysis summary |
| 5 | Add technician MICs to an existing threshold comparison |
| 6 | [CLSI QC ranges](#clsi-qc-ranges): add or check ranges in the `QCCLSI` sheet |

For an analysis, choose the run mode (Standard or Comparison), log base, MIC
threshold(s) (default 0.085), S/I/R interpretation, and files. Press Enter to
accept defaults.

Files are chosen by number: a single file (`3`), a range (`1-4`), or a mix
(`1-4, 7, 9-12`). Type `all` to run every file in the folder. If any part of the
entry isn't valid, nothing is selected and you're asked again.

Each run is recorded under your Windows login name.

The configuration summary shows the settings, config sheets loaded, CLSI QC
status, and every table with adjusted starting concentrations. Press Enter to
start or `r` to restart. The run's folder is created only after
you press Enter, so restarted runs leave nothing behind.

If `technician_mics/` has worksheets, you're asked at the end of the run whether
to add them to the results (see [Technician MICs](#technician-mics)).

Terminal messages use status labels:

| Label     | Meaning                                                              |
|-----------|----------------------------------------------------------------------|
| `[ OK  ]` | Choice accepted or file saved                                        |
| `[WARN ]` | Minor issue; the run continues normally                              |
| `[ALERT]` | Result needs review (possible contamination, starting-concentration issue) |
| `[FAIL ]` | CLSI QC failure                                                      |
| `[ERROR]` | A table or row could not be processed, or invalid input              |

## Breakpoints

**Check/update** compares the `breakpoints` sheet with CLSI and/or EUCAST for the
organism groups you pick. Differences are listed first and nothing changes until
you confirm. Updating then:

- saves a backup (`config_backup_<date>_<time>.xlsx`) next to the config
- corrects S/I/R values that differ and adds missing group/drug rows
- fills the `Guideline` column (CLSI or EUCAST)
- writes `config_update_report_<date>_<time>.xlsx` listing every change

With both guidelines chosen, CLSI is used first and EUCAST only where CLSI has no
breakpoint. Only classifications the tool recognizes (e.g. `Enterobacterales`,
`Staphylococcus`, `Pseudomonas`) are checked; others are left untouched. Backup
and report files are not shown in the dataset list.

**Export** writes the chosen tables (MIC, Disk, ECV, Veterinary) to
`results/breakpoints/Breakpoints_<date>_<time>.xlsx`.

The WHONET tables are for non-commercial use only (MGB Open Access License 1.0)
and don't include CLSI/EUCAST footnotes or dosing conditions. Verify against
CLSI M100/EUCAST before clinical use.

## CLSI QC Ranges

Keeps the `QCCLSI` sheet of `config.xlsx` up to date with the current CLSI MIC QC
ranges (option 6, or **Tools › QC ranges…** in the desktop version).

1. The latest ranges are downloaded from the WHONET tables (see [Setup](#setup)
   for offline use).
2. Choose the CLSI year and the QC strains. Strains already in the config are
   selected, and by default only drugs already used in the config are added.
3. Review the proposed changes:
   - **Add**: ranges missing from the sheet (selected by default)
   - **Update**: existing ranges that differ from CLSI (not selected; review each one)
4. Confirm. The tool then:
   - saves a backup (`config_backup_<date>_<time>.xlsx`) next to the config
   - writes the selected rows to the `QCCLSI` sheet
   - writes `QCCLSI_update_report_<date>_<time>.xlsx` listing every change

New strains need a **Code** that matches the plate sheet name used for that
strain (e.g. `25922`), or the QC check won't find them. The ATCC number is
suggested by default.

If a drug name in the config isn't recognized, add it to `drug_aliases.csv` with
its WHONET code (e.g. `Rifampicin,RIF`). The file is in the `.clsi_qc_updater`
folder in your Windows user folder; the desktop version opens it with
**Drug aliases…**.

Close the config in Excel before applying changes. Backup and report files are
not shown in the dataset list. Ranges are MIC (broth microdilution) only, from
the WHONET tables (MGB Open Access License 1.0); verify against CLSI M100 before
use in the lab.

## Technician MICs

Technicians' manual MICs go in `technician_mics/` as Excel worksheets. Each
technician has a sheet named `MIC Technician 1`, `MIC Technician 2` (or 3), with
one or more blocks like this:

| Table 1          |        |            |                |                  |
|------------------|--------|------------|----------------|------------------|
| **Plate ID**     | **Strain** | **Gentamicin** | **Ciprofloxacin2** | **Ciprofloxacin128** |
| GNP_16112026-3-5 | 1601   | 0.5        | 0.25           | <0.125           |

- MICs are numbers or `<x` / `>x`.
- A drug run at two starting concentrations gets its top concentration added to
  the name (`Ciprofloxacin2`, `Ciprofloxacin128`).
- Rows are matched to the results by Plate ID (capitalization, spaces, `_`/`-`
  and a `-FB` tag ignored), strain (a `DN`/`DNC` prefix ignored) and drug (small
  spelling differences are allowed and listed in the Merge log).
- Test compounds (`UM…`) are left out.

**Adding them to results** (end of a run, or options 4/5) saves new files next to
the results; the originals are not changed. Run with S/I/R on, otherwise CA can't
be scored.

| Sheet / column | Contents |
|----------------|----------|
| MIC Technician 1/2 | Technician MICs, before `MIC @`. Green = same, yellow = one dilution apart, red = more |
| EA / CA / Error | Per technician: EA (within one dilution of `MIC @`), CA (same S/I/R), error type |
| EA&CA Summary | n, EA, CA, mE, ME (`MIC @` S, technician R), VME (`MIC @` R, technician S), and every disagreement. Comparison files: per threshold, ranked |
| Error detail | Comparison files only: every EA failure and categorical error, by threshold |
| Merge log | Who, when, files, rows and plates matched, warnings |

## OD600 Scoring Workbook

Lines up every well's OD600 with the technicians' MICs, for a ROC / Youden
analysis to choose the OD threshold. Uses Tecan files from `datasets/` and the
worksheets in `technician_mics/` (Technicians 1 to 3; names are remembered on
the computer).

Each well gets a 1 (growth) / 0 (no growth) per technician from their MIC, plus
Votes, Consensus and Unanimous columns. Control wells are scored from their OD
(below 0.05 = 0, 1.0 or above = 1). The file is saved as
`results/MIC_OD600_combined_<date>_<time>.xlsx` with a Log sheet. Tecan exports
only.

## Output

Each run gets its own folder in `results/`, named by date, time and user, so
runs never overwrite each other.

```
results/
├── run_log.xlsx
├── MIC_OD600_combined_<date>_<time>.xlsx        (OD600 scoring workbook)
├── breakpoints/                                 (breakpoint exports)
└── 2026-11-30_132606_<usr>/
    ├── analysis_summary_2026-11-30_132606.xlsx
    ├── mic_threshold_comparison_2026-11-30_132606.xlsx   (comparison mode only)
    ├── MIC_long_2026-11-30_132606.xlsx                   (technician MICs added)
    ├── Combined_summary_MIC_<date>_<time>.xlsx           (technician MICs added)
    ├── Combined_threshold_MIC_<date>_<time>.xlsx         (technician MICs added, comparison mode)
    ├── run_settings.txt
    ├── config_used.xlsx
    └── <file>/<sheet>/<plate>/
        ├── 01_<compound>_curve.png
        └── _SUMMARY.txt
```

| File                                  | Contents |
|---------------------------------------|----------|
| `run_log.xlsx`                        | One row per run: who ran it, when, files included, summary file, run folder (click to open), mode, threshold(s), script version |
| `analysis_summary_<date>_<time>.xlsx` | All compounds: MIC, starting concentration, IC50, fit statistics, S/I/R, CLSI QC. *CLSI QC* tab lists QC strains only |
| `mic_threshold_comparison_<date>_<time>.xlsx` | Comparison mode only: MIC, S/I/R and CLSI QC at each threshold, plus a *Run Info* tab |
| `MIC_long_<date>_<time>.xlsx`         | Technician MICs, one row per plate and drug |
| `Combined_summary_MIC_…` / `Combined_threshold_MIC_…` | Results with technician MICs and agreement (see [Technician MICs](#technician-mics)) |
| `run_settings.txt`                    | Settings, files and config used for the run |
| `config_used.xlsx`                    | Copy of the config file as it was at run time |
| `<file>/<sheet>/<plate>/`             | Curve plot per compound and a text summary (`_SUMMARY.txt`) |

Red rows in the summary mean no valid IC50 or R² below 0.90. In the comparison
file, `SIR_Consistent` shows whether S/I/R agrees across thresholds and
`QC_Consistent` whether the QC result does.

If `run_log.xlsx` is open in Excel when a run finishes, that run isn't added to
the log (the end-of-run recap flags this). Everything else is still saved in the
run folder, and `run_settings.txt` has the same details.
