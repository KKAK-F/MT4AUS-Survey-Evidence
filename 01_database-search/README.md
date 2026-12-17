# 01 Raw results and screenshots, six databases

> 中文版：[README.zh-CN.md](README.zh-CN.md)

This folder holds the **full set of raw hits from the search stage**: 13 topic groups × 6 databases = 78 searches, 5035 records, none deduplicated or screened. Each filename includes a search ID (C01–C06, S01, S02, S03a, S03b, S04, S05 or E00). Match this ID to the `检索批次` column in the aggregate workbook.

## Layout

- Six database subfolders (`01_Google_Scholar` … `06_arXiv`)

    - Per-search result files plus `screenshots/`; Google Scholar also has `pop_export/` (native Publish or Perish `.pxa` sessions).

- Six per-database aggregate workbooks ([01_Google_Scholar_raw-records.xlsx](01_Google_Scholar_raw-records.xlsx) … [06_arXiv_raw-records.xlsx](06_arXiv_raw-records.xlsx))

    - The 13 groups of a database stacked into a single sheet, for whole-database browsing and machine reading.

## Structure of the aggregate workbooks

All six share one layout, which matters if you script against them:

| Rows | Content |
|---|---|
| 1 | empty |
| 2 | title (e.g. "Google Scholar 检索结果汇总") |
| 3 | "汇总数据" |
| 4 | empty |
| 5 | header |
| 6+ | records, ordered by search ID |

So record count = total rows − 5. Per database: Google Scholar 2559, ACM 1601, IEEE 154, SpringerLink 333, ScienceDirect 344, arXiv 44.

## Databases at a glance

| Subfolder | Records | Field in force | File form | Screenshots |
|---|---:|---|---|---:|
| `01_Google_Scholar` | 2559 | PoP Keywords (bare terms) | 13 native PoP CSVs + 13 `.pxa` sessions | 13 |
| `02_ACM` | 1601 | All (Full-Text Collection) | 13 structured CSVs | 13 |
| `03_IEEE` | 154 | All / All Metadata | 13 CSVs (28 columns native, 3 groups page-assembled) | 15 |
| `04_SpringerLink` | 333 | site-wide search box | 13 CSVs + 17 result-page HTML snapshots | 13 |
| `05_ScienceDirect` | 344 | Quick Search | 12 CSVs + 12 native RIS files | 13 |
| `06_arXiv` | 44 | `all` + `submittedDate` | 13 CSVs + 12 Export-API XML responses | 14 |

One of the 78 searches produced no result file: ScienceDirect C05 (embodied agents), 0 hits. Hence 77 result sets (CSV / RIS / XML of the same search count as one result set; screenshots are separate).

## Suggested reading order

1. Read the database READMEs (`01_Google_Scholar`, `02_ACM`, … `06_arXiv`) first — they carry per-search counts, query excerpts and filename mappings.
2. Then read each `screenshots/` README to see how the file counts relate to the counts shown on the result pages.
3. Use `0X_xxx_raw-records.xlsx` for whole-database summaries and the raw files in the subfolders for per-search data. The aggregates only stack rows; no field values are altered.

## Note

- Every number here is a **raw, undeduplicated hit**. Do not mix these with the row counts in `../02_within-database/`.
- Google Scholar records are "records actually saved" (PoP cap of 200, 159 for S03b), not the hit total the site reported.
- Files and screenshots may differ for technical reasons (pagination drift, live index fluctuation); each database README documents these, and no gap has been silently smoothed over.
