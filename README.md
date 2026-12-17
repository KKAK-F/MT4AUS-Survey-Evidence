# MT4AUS Survey Evidence

English · [简体中文](README.zh-CN.md)

This repository documents the literature search, study selection and classification for a survey of **metamorphic testing for autonomous and unmanned systems**. The six databases yielded **5,035 saved records**. [included-studies.xlsx](06_full-text/included-studies.xlsx) and [study-classification.xlsx](06_full-text/study-classification.xlsx) contain the same **106 distinct titles**.

## Search and selection

| Stage | Evidence | What the files show |
|---|---|---|
| 01 · [Database search](01_database-search/README.md) | Exports, screenshots and six aggregate workbooks | 13 query groups per database, 78 searches, 5,035 saved records |
| 02 · [Within-database deduplication](02_within-database/README.md) | One workbook per database | 2,939 records remain after removing 2,096 duplicates within databases |
| 03 · [Cross-database deduplication](03_cross-database/README.md) | [cross-database-deduplication.xlsx](03_cross-database/cross-database-deduplication.xlsx) | 2,125 retained groups. The provenance fields account for 2,373 source IDs |
| 04 · [Title and keyword screening](04_title-and-keyword/README.md) | [title-and-keyword-screening.xlsx](04_title-and-keyword/title-and-keyword-screening.xlsx) · [full_text_and_note.xlsx](06_full-text/full_text_and_note.xlsx) | 137 candidates, including 41 with a review note and 96 with a blank note |
| 05 · [Snowballing](05_snowballing/README.md) | [snowballing-candidates.xlsx](05_snowballing/snowballing-candidates.xlsx) | 7 listed candidates. The final list marks 8 records as coming from snowballing |
| 06 · [Full-text review and classification](06_full-text/README.md) | [included-studies.xlsx](06_full-text/included-studies.xlsx) · [study-classification.xlsx](06_full-text/study-classification.xlsx) · [Codebook](06_full-text/classification-codebook.txt) | 98 database records and 8 snowballing records |

## Search coverage

The target cut-off was **31 October 2026**. The counts refer to saved records. Select a database name to see the search fields, filters and details for each query group. File dates can reflect collection after the cut-off.

| Database and search guide | Saved | After within-database deduplication | Search method |
|---|---:|---:|---|
| [Google Scholar](01_database-search/01_Google_Scholar/README.md) | 2,559 | 1,934 | Publish or Perish, up to 200 results per query, years 0–2026 |
| [ACM Digital Library](01_database-search/02_ACM/README.md) | 1,601 | 632 | Full-Text Collection, publication date check |
| [IEEE Xplore](01_database-search/03_IEEE/README.md) | 154 | 81 | All / All Metadata, year selector starts at 2018 |
| [SpringerLink](01_database-search/04_SpringerLink/README.md) | 333 | 107 | Site-wide search, year filter 2016–2026 |
| [ScienceDirect](01_database-search/05_ScienceDirect/README.md) | 344 | 154 | Quick Search, including 7 records beyond the cut-off |
| [arXiv](01_database-search/06_arXiv/README.md) | 44 | 31 | All fields, submission dates from 1 January 2016 through 31 October 2026 |
| **Total** | **5,035** | **2,939** | |

## How to trace a study

1. Find the study in column F (`Title`) of `included-studies.xlsx`. For database records, look up the `Merged Record ID` from column A in column A of `title-and-keyword-screening.xlsx` and column B of `cross-database-deduplication.xlsx`.
2. In `cross-database-deduplication.xlsx`, check `Merged Source Databases`, `Merged Source Files` and `Merged Record ID List`. The workbooks retain the original field names and source filenames. Search the [filename map](filename-map.csv) for an original filename to find its current English path.
3. For example, `M000001` belongs to group `G000001` and comes from Google Scholar and ACM. Look for `C01` in both database folders to compare the exports and screenshots.
4. Records marked `snowrolling` in column D (`Source File`) have no database ID. Match them by title. Counting only the IDs in column A would omit eight studies.

## Evidence coverage and differences in counts

- **Cross-database sources.** The [group breakdown](03_cross-database/README.md) accounts for 248 merged duplicates. The source lists omit 566 of the 2,939 records from the preceding stage. The available files do not explain the difference.
- **Screening decisions.** `title-and-keyword-screening.xlsx` covers only the 137 shortlisted candidates. `included-studies.xlsx` includes all 96 records with a blank `Exclusion Reason` in [full_text_and_note.xlsx](06_full-text/full_text_and_note.xlsx), plus two records with notes, `M000009` and `M000093`.
- **Snowballing.** The [candidate comparison](05_snowballing/README.md) lists the additional title in the final workbook. The package contains no separate full-text exclusion log or quality assessment form.

When citing the data, include the [repository URL](https://github.com/KKAK-F/MT4AUS-Survey-Evidence), the version you used and the stage to which the counts refer so readers can verify them.
