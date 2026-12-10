# SMP Annual — FRBNY Survey Modal Forecasts Pipeline

Automated extraction of the **annual "Federal Funds Target Rate or Range Modal Forecasts"** from the Federal Reserve Bank of New York survey *Results* PDFs (Survey of Market Expectations from 2025, Survey of Market Participants before).

**Provider**: AfricaAI | **Dataset**: SMP | **Country**: USA | **Frequency**: Annual
**Source**: https://www.newyorkfed.org/markets/survey_market_participants
**Unit**: percent (rates), count (number of respondents)

This is the annual runbook. It uses the same pipeline as the quarterly runbook (`SMP_Runbook_Quaterly`); only the columns it keeps, the output codes and the file names differ. Shared reference material (runbook document, sample data, sample PDFs, technical notes) is in `../Project_information/`.

---

## Quick start

```bash
cd SMP_Runbook_Annual
python main.py
```

Each run:

1. Opens the FRBNY survey page in a stealth Chrome browser and reads every release that has a **Results** link.
2. Compares them with `state.json` and keeps the ones not handled yet.
3. Downloads each new Results PDF by clicking its link.
4. Finds the modal-forecast table and keeps its **year** columns.
5. Writes a DATA `.xls`, a META `.xls` and a ZIP per release, and refreshes `output/latest/`.
6. Records the release in `state.json`.

If nothing is new, the run logs `NO NEW DATA - last available data was for <Month Year>` and exits without writing anything.

Exit code: `0` on success, no new data, or a release without annual columns; `1` if nothing could be read or the newest release failed.

---

## What is collected

For the question *"Provide your estimate of the most likely outcome (i.e., the mode) for the target federal funds rate or range…"* the PDF shows a table of FOMC meetings, then a table of quarters that ends with one or more **year** columns:

```
            2027 Q1 … 2028 Q4 | 2029 | 2030
25th Pctl     3.13%     2.88% | 2.88% | 2.88%
Median        …               | 3.13% | 3.13%
75th Pctl     …               | 3.38% | 3.38%
# Resp.       61         54   |  56   |  56
```

The pipeline keeps only the year columns.

| Column code | Description |
|---|---|
| `SMP.TARGETRATE.25THPERCENTILE.A` | Estimates of the most likely outcome, Target Rate, 25th Percentile |
| `SMP.TARGETRATE.MEDIAN.A` | Estimates of the most likely outcome, Target Rate, Median |
| `SMP.TARGETRATE.75THPERCENTILE.A` | Estimates of the most likely outcome, Target Rate, 75th Percentile |
| `SMP.TARGETRATE.NUMBEROFRESPONDENTS.A` | Estimates of the most likely outcome, Target Rate, Number of Respondents |

The data is **not cumulative**: each PDF carries its own years, so each release produces its own DATA file. There is no master file.

### Releases without year columns

Year columns first appear in **March 2021**. Earlier releases end the table with quarters and half-years only. The pipeline does not rely on that date: it reads every PDF, and when the table is found but has no year column it records the release under `no_data` in `state.json` and writes no output. Such a release is not downloaded again.

If the **newest** release has no year columns, the run logs a warning, because every release since March 2021 has had them and their absence may mean the layout changed.

---

## Output

```
downloads/<YYYYMMDD_HHMMSS>/<YYYY-MM>/<original name>.pdf

output/<YYYYMMDD_HHMMSS>/<YYYY-MM>/SMP_A_DATA_<YYYYMMDD>.xls
output/<YYYYMMDD_HHMMSS>/<YYYY-MM>/SMP_A_META_<YYYYMMDD>.xls
output/<YYYYMMDD_HHMMSS>/<YYYY-MM>/SMP_A_<YYYYMMDD>.zip

output/latest/<YYYY-MM>/...        wiped and refilled by every run that produces output
```

* `<YYYYMMDD_HHMMSS>` is the run timestamp; `<YYYY-MM>` is the release month; `<YYYYMMDD>` in file names is the run date.
* `output/latest/` mirrors the most recent run that produced files.
* Every downloaded PDF is kept, including those without year columns.

### DATA file layout

```
(blank) | SMP.TARGETRATE.25THPERCENTILE.A | SMP.TARGETRATE.MEDIAN.A | SMP.TARGETRATE.75THPERCENTILE.A | SMP.TARGETRATE.NUMBEROFRESPONDENTS.A
(blank) | Estimates of the most likely outcome, Target Rate, 25th Percentile | … | … | …
2029    | 3.38 | 3.63 | 3.78 | 56
2030    | 3.13 | 3.38 | 3.63 | 56
```

This is the template `../Project_information/SMP_A_DATA_20261120.xlsx` (the October 2026 release), which the pipeline reproduces exactly. The two header rows, the blank first cells and the column order are fixed in `config.py`. The year is written as text, as in the template; rates as numbers without the percent sign; respondents as integers.

### META file

One row per column code, `FREQUENCY = A`. Static fields come from `config.META_STATIC`; `LAST_RELEASE_DATE` is the nearest business day one month after the "Received by" date on the PDF cover, at `10:00:00`.

---

## How year columns are recognised

Nothing is tied to particular years or positions:

* **Header patterns** — `config.YEAR_PATTERNS` matches a whole column header such as `2029`, `Year-end 2029`, `YE 2029`, `End of 2029`, `2029 YE`, `FY2029`. Quarter (`2027 Q3`, `3Q27`) and half-year (`2019 H1`) patterns are tried first, so those are never mistaken for years.
* **Table location** — the table is the one under the question; it is recognised by having quarter, half-year or year columns. The years may share the quarterly table, sit in a separate table after it, spill onto the next page, or appear without any quarters.
* **Guard** — with `YEAR_AFTER_QUARTERS = True`, a year column must come after the last quarter printed in the release (quarters to 2028 Q4 → years from 2029). This stops a stray fragment of a two-line header from being read as an annual column.
* **Boundaries** — the next numbered question (`3b)`) ends the region, so the `10-yr Average / Longer Run` table below is never read.

---

## Configuration (`config.py`)

| Setting | Default | Meaning |
|---|---|---|
| `HEADLESS_MODE` | `True` | Run Chrome without a window. Must be `True` in Docker. |
| `BULK_MODE` | `True` | Handle every release not yet in `state.json` (oldest first). `False` = newest release only. |
| `TARGET_RELEASE` | `None` | `'YYYY-MM'` to process one specific release. Overrides `BULK_MODE`. |
| `SKIP_IF_PROCESSED` | `True` | Skip releases already in `processed` or `no_data`. `False` forces a re-run. |
| `MAX_FAILED_ATTEMPTS` | `2` | A failing release is retried on later runs until it has failed this many times. |
| `BULK_MAX_WORKERS` | `4` | Worker processes for PDF extraction; they run while the downloads continue. |
| `YEAR_PATTERNS` | see file | Column headers counted as years. |
| `YEAR_AFTER_QUARTERS` | `True` | Accept a year column only after the last quarter. |
| `OCR_FALLBACK_ENABLED` | `True` | Use OCR when the PDF text layer cannot be read. |

The other keyword lists (`ANCHOR_PHRASES`, `ANCHOR_KEYWORD_SETS`, `TABLE_TITLE_KEYWORDS`, `ROW_LABEL_PATTERNS`, `QUARTER_PATTERNS`, `HALF_YEAR_PATTERNS`, site keywords) are the same as in the quarterly runbook.

---

## State tracking (`state.json`)

```json
{
  "processed": {
    "2026-10": {
      "label": "October 2026",
      "url": "https://www.newyorkfed.org/…/oct-2026-sme-results.pdf",
      "pdf": "downloads\\…\\2026-10\\oct-2026-sme-results.pdf",
      "output": "output\\…\\2026-10\\SMP_A_DATA_20261210.xls",
      "received_by": "2026-10-19",
      "last_release_date": "2026-11-19T10:00:00",
      "years": ["2029", "2030"],
      "method": "text",
      "processed_at": "…"
    }
  },
  "no_data": {
    "2020-12": { "reason": "target table found on page(s) [5] but it has no year columns …", "pdf": "…", "checked_at": "…" }
  },
  "failed": {
    "2014-01": { "error": "…", "attempts": 2, "failed_at": "…" }
  },
  "last_release": "2026-10"
}
```

* `processed` — output files written.
* `no_data` — PDF read, table found, no year columns; not downloaded again.
* `failed` — could not be read; retried until `attempts` reaches `MAX_FAILED_ATTEMPTS`.
* To reprocess a release, delete its entry and run again, or use `TARGET_RELEASE` with `SKIP_IF_PROCESSED = False`. To rebuild everything, delete `state.json`.

---

## How it works

```
main.py -> orchestrator.main()
             |-- scraper.download()                 one browser session, click downloads
             |-- extractor.extract(pdf)             worker processes, started as each PDF lands
             |     question -> tables after it -> columns by x-position -> year columns
             |     fallbacks: keyword match, table title, OCR
             |     NoAnnualData when the table has no year column
             |-- file_generator.generate_files()    DATA + META + ZIP per release
             |-- scraper.mark_processed() / mark_no_data() / mark_failed()
             `-- file_generator.refresh_latest()
```

**Download and extraction overlap.** Each PDF goes to an extraction worker process the moment it is saved, while the browser fetches the next one. Files and `state.json` are written by the main process as each extraction finishes; if the scraper stops part way, every PDF already downloaded is still processed.

Scraper, table reconstruction from word positions, OCR fallback and safety checks are described in the quarterly README and in `../Project_information/Claude.md`.

---

## Tests carried out

| Test | Result |
|---|---|
| October 2026 vs template `SMP_A_DATA_20261120.xlsx` | Exact match |
| All 103 Results PDFs (Jan 2014 – Oct 2026) | 46 with year columns extracted, 52 recorded as no annual data, 5 failed (early-2014 range layout) |
| OCR year values vs rendered page images (Nov 2022, Dec 2022, Mar 2023, Dec 2023, Nov 2024, Jun 2025) | All match |
| Synthetic PDFs: new years in the quarterly table; `YE 2030` headers; years in a separate table; years on the next page; years without quarters; no years; longer-run table below | 7 / 7 pass |

---

## Requirements

Same as the quarterly runbook: `selenium`, `undetected-chromedriver`, `selenium-stealth`, `beautifulsoup4`, `requests`, `PyMuPDF`, `pytesseract` + Tesseract, `Pillow`, `xlwt`, `python-dateutil`, Google Chrome. All are pre-installed in the SIMBA Docker image.

---

## Troubleshooting

| Symptom | What to do |
|---|---|
| `NO NEW DATA` but a new release is on the site | The row has no Results link yet (see "Awaiting results for"), or the release is in `failed` / `no_data`. |
| `newest release has no year columns` warning | Open the PDF. If the years are there under a new header style, add a pattern to `YEAR_PATTERNS`, delete the `no_data` entry and run again. |
| `Column '…' ignored: a year column must come after the last quarter` | A year header appeared before the quarters ended. Check the PDF; set `YEAR_AFTER_QUARTERS = False` if the layout really does that. |
| `Target table not found` | The question wording changed beyond the fallbacks. Add the new wording to `ANCHOR_PHRASES`. |
| `values were read by OCR` | Spot-check the numbers against the PDF. |
