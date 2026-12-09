# Australian Universities Sector Data
Trend data sourced from public finance, staffing, students and research datasets about Australian universities' outputs and other results with reference to the UK Teaching Excellence Framework. Data were downloaded from published spreadsheets, docx files, and PDFs. 

> **Status: work in progress.** The code is being reviewed and committed when I have time, so this repository does not yet hold the whole project.
> Scripts are in Python, R, and RMD.
> Data were converted to JSON in `data/` through `rmd/R/helpers.R` and do not parse `Source/`. The R Markdown files read the JSON. This keeps all the extraction logic in one place.

## Run

**Platform: Windows.** The project is designed for and tested on Windows. It is not set up for Mac or Linux.

### Prerequisites

- **Node 18+**. Run `npm install` once. Puppeteer downloads its own Chromium for the PDF step.
- **R 4.3+** for the analysis pages, with `rmarkdown`, `knitr`, `jsonlite`, `dplyr`, `plotly`, `DT`, `crosstalk`, `lme4`, `quantreg`, `frontier` and `Benchmarking`, plus **pandoc** (bundled with RStudio).
- The published source files in `Source/`.
- Scripted in RStudio and VS Code.

### Analysis pages

Render from inside `rmd/`, because each page sources `R/helpers.R` relative to that folder:

```
cd rmd
Rscript -e "rmarkdown::render('sector-overview.Rmd')"
```

### Adding a new year of data

1. Save the new published file in `Source/` next to the previous years' files.
2. If its extractor uses a fixed file list, add the file to it. Several extractors pick up the newest file automatically. For example, `extract-completion.js` uses the newest Section 17 file.
3. Run `npm run build:all`, then re-render the analysis pages.

New institutions, or new spellings of an existing name, are added as aliases in `data/institutions.json`. Every extractor resolves names through that file.

## Data sources

All the data are public, but none of it comes from an API. Each file was downloaded from the publisher's website and saved in `Source/`. The files have to be downloaded manually (yes, the dreaded M-word) because of site blocking. The raw files are **not** stored in this repository because of their size. To rebuild `data/` from scratch, download them again as described below.

You only need this step to refresh or rebuild the data. The processed JSON in `data/` then allows you to run the scripts and produce the outputs.

### Before you start

- **Keep the publisher's file names.** Most extractors look for a file by its exact name, or by a pattern based on it. A renamed file is skipped or stops the extractor.
- **Unzip archives into a folder named after the zip.** QILT and some Department of Education releases come as zip files. The extractors expect the zip's own folder structure, for example `Source/gos_2024_national_report_tables/GOS_2024_National_Report_Tables.xlsx`.
- **Take the `.xlsx` version** where a page offers both Excel and ODS.
- **When a file is reissued**, keep the corrected version. Higher Education Statistics Collection files with `revised` or `updated` in the name are used in preference to the original (see `scripts/lib/heims-files.js`).
- The exact file name each extractor expects is listed near the top of its script in `scripts/`.

### What to download

| Data | Where to get it | What to save in `Source/` | Read by |
|---|---|---|---|
| **Finance publication**, 2018–2024 | Department of Education, [Finance publication](https://www.education.gov.au/higher-education-publications/finance-publication) | One workbook per year: `finance_2018.xlsx`, then `Finance 2019.xlsx` to `Finance 2024.xlsx` | `extract-finance.js` |
| **Student data** (Selected Higher Education Statistics, Sections 1–17), 2021–2025 releases | Department of Education, [Student data](https://www.education.gov.au/higher-education-statistics/student-data) | One file per section and year. Both naming styles work, e.g. `2021 Section 1 - Commencing students.xlsx` and `2024_Section1_Commencing_Students.xlsx` | `extract-heims-sections.js`, `extract-completion.js`, `extract-jrg-heims.js` |
| **Student data, 2017–2020** (Sections 1–5, `.xls`) | Same page, earlier years | `Source/heims-pre-jrg/` | `extract-jrg-heims.js` |
| **Staff data**, 2021–2025 | Department of Education, [Staff data](https://www.education.gov.au/higher-education-statistics/staff-data) | e.g. `2025 Staff 1 Full-time Equivalence.xlsx`, `2025 Staff 2 Numbers.xlsx`, `2025 Staff A2 Student Staff Ratios.xlsx` | `extract-staff.js` |
| **Research income (HERDC), HERD expenditure, HDR completions and Research Block Grants** | Department of Education, [Research block grants: consolidated time series](https://www.education.gov.au/research-block-grants/consolidated-time-series-data) | `Research and development income time series - 1992-2024.xlsx`, `HERD time series 1992 to 2022.xlsx`, `Higher degree by research student completions time series.xlsx`, `Research block grants time series 2021-2026.xlsx` | `extract-research.js` |
| **Funding clusters and indexed rates**, 2016–2027 | Department of Education, [Funding clusters and indexed rates](https://www.education.gov.au/higher-education-loan-program/approved-hep-information/funding-clusters-and-indexed-rates) | `Source/funding-clusters/` (CSV to 2020, Excel from 2021) | Reference data for the JRG analysis |
| **Funding determinations**, 2026 | Department of Education, [HEIMS Online determinations](https://app.heims.education.gov.au/HeimsOnline/IPInfo/Determination) | `Source/Determinations/Report.pdf`, `Report (1).pdf`, … | `extract-determinations.js` |
| **Student Experience Survey (SES)**, 2020–2025 national report tables | QILT, [SES](https://www.qilt.edu.au/surveys/student-experience-survey-(ses)) | File and folder names per year are listed in `SES_FILES_BY_YEAR` in `extract-ses.js` | `extract-ses.js` |
| **Graduate Outcomes Survey (GOS)**, 2020–2025 national report tables | QILT, [GOS](https://www.qilt.edu.au/surveys/graduate-outcomes-survey-(gos)) | File and folder names per year are listed in `GOS_FILES_BY_YEAR` in `extract-gos.js` | `extract-gos.js` |
| **UK TEF indicators**: one workbook per provider, plus the all-providers CSV (2025-2 release) | Office for Students, [TEF data dashboard](https://www.officeforstudents.org.uk/data-and-analysis/tef-data-dashboard/) | `Source/UK TEF/<UKPRN>_TEF_workbook.xlsx` and `Source/UK TEF/TEF_CSV_2025-2_all_providers.csv` | `extract-tef.js`, `extract-tef-years.js` |
| **UK TEF 2023 outcomes** (Gold, Silver, Bronze) | Office for Students, [TEF 2023 outcomes](https://tef2023.officeforstudents.org.uk/) | `Source/UK TEF/Outcomes Portal - Active Final Outcomes.xlsx` | `extract-tef-ratings.js` |
| **TEQSA National Register** | [TEQSA National Register](https://www.teqsa.gov.au/national-register) | Nothing to download but scrapped for information about registrations. `npm run extract:teqsa` fetches each provider's page itself | `extract-teqsa.js` |

### Known issues in the source data

- **Determination PDFs have generic names.** The HEIMS portal exports every determination as `Report.pdf`, `Report (1).pdf` and so on. `extract-determinations.js` identifies each one through a hand-made catalogue of these file names, so the PDFs must be downloaded in the same order. If you download them again, check each PDF's page-1 header against the catalogue at the top of the script.
- **HEIMS data notes.** The Department of Education has published corrections and cautions, for example on 2022 commencing students in Initial Teacher Education at Southern Cross University, on 2020 disability enrolments, and on the reissued 2021–2022 Low SES and regional data. These are recorded in `Source/Education-Notes.txt`.
- **Some files in `Source/` are background reading only.** No script reads them, for example the Universities Accord final report and the UK REF 2021 results.

## Limitations

- **Institution level only.** None of the sources give campus-level data.
- **Single-year fields.** Student, staff, SES and GOS values are stored under year-specific field names in the profiles (for example `totalEnrolments2024`). Finance and research are by year. See the note at the top of `rmd/R/helpers.R`.
- **TEF estimates are illustrative.** The Australian TEF-equivalent bands reconstruct the UK's contextual benchmark from institution-level data. They are not an official rating.
- **Estimations from an economic lens** When I refer to "efficiency" (unless otherwise specified), I mean efficiency from an economic lens: inputs lead to outputs. 
- **Associations, not causes.** The regression and efficiency results describe associations.
