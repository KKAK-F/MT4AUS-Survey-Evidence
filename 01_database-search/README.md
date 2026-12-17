# 01 Search results and screenshots from six databases

> [简体中文](README.zh-CN.md)

This folder contains **all raw search results**. The 13 query groups across six databases produced 78 searches and 5,035 records before deduplication or screening. The IDs in the filenames (C01–C06, S01, S02, S03a, S03b, S04, S05 and E00) correspond to the `Query Batch` column in the summary workbooks.

## Folder structure

- Six database folders (`01_Google_Scholar` through `06_arXiv`)
  - Each contains result files for individual queries and a `screenshots/` folder for results pages. Google Scholar also has a `pop_export/` folder with native Publish or Perish `.pxa` session files.
- Six database summary workbooks, from [01_Google_Scholar_raw-records.xlsx](01_Google_Scholar_raw-records.xlsx) to [06_arXiv_raw-records.xlsx](06_arXiv_raw-records.xlsx)

## Summary workbook layout

All six workbooks use the same layout.

| Row | Contents |
|---|---|
| 1 | Blank |
| 2 | Title, for example `Google Scholar Search Results Summary` |
| 3 | `Summary Data` |
| 4 | Blank |
| 5 | Column headers |
| 6 onward | Records sorted by query ID, with one worksheet per database |

Subtract five from the total row count to get the number of records. Google Scholar has 2,559, ACM 1,601, IEEE 154, SpringerLink 333, ScienceDirect 344 and arXiv 44.

## Database comparison

| Folder | Records | Search field used | Result files | Screenshots |
|---|---:|---|---|---:|
| `01_Google_Scholar` | 2,559 | PoP Keywords (unquoted term) | 13 native PoP CSV exports and 13 `.pxa` sessions | 13 |
| `02_ACM` | 1,601 | All (Full-Text Collection) | 13 CSV files compiled from search results | 13 |
| `03_IEEE` | 154 | All / All Metadata | 13 native or page-derived CSV files (28 columns) | 15 |
| `04_SpringerLink` | 333 | Site-wide search box | 13 compiled CSV files and 17 HTML snapshots of results pages | 13 |
| `05_ScienceDirect` | 344 | Quick Search | 12 CSV files and 12 native RIS exports | 13 |
| `06_arXiv` | 44 | `all` and `submittedDate` | 13 CSV files and 12 XML responses from the Export API | 14 |

Only one of the 78 searches produced no result file. ScienceDirect C05 (embodied agents) returned zero hits. Counting each database and query combination once gives **77 result sets**. CSV, RIS and XML files for the same search represent different formats of the same results. Screenshots are counted separately.

## Suggested reading order

1. Start with the README in each database folder, from `01_Google_Scholar` and `02_ACM` through `06_arXiv`, for counts by group, query summaries and filenames.
2. Read the README under `screenshots/` for each database to compare saved counts with the counts displayed on the results pages.
3. Use `0X_xxx_raw-records.xlsx` for a whole database or the original result files in its subfolder for individual queries. The summary workbooks concatenate the records without changing field values.

## Interpreting the counts

- All figures here count **hits before deduplication**. Keep them separate from the row counts in `../02_within-database/`.
