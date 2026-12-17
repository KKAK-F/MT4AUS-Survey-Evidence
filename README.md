# MT4AUS Survey Evidence

English · [简体中文](README.zh-CN.md)

This repository documents the literature search and study selection for a survey of **metamorphic testing for autonomous and unmanned systems**. The six databases yielded **5,035 saved records**. The [final study list](06_full-text/included-studies.xlsx) and [classification workbook](06_full-text/study-classification.xlsx) contain the same **106 distinct titles**.

## Search and selection

| Stage | Evidence | What the files show |
|---|---|---|
| 01 · [Database search](01_database-search/) | Exports, screenshots and six aggregate workbooks | 13 query groups per database, 78 searches, 5,035 saved records |
| 02 · [Within-database deduplication](02_within-database/) | One workbook per database | 2,939 records remain after removing 2,096 duplicates within databases |
| 03 · [Cross-database deduplication](03_cross-database/) | [Merged records](03_cross-database/cross-database-deduplication.xlsx) | 2,125 retained groups. The provenance fields account for 2,373 source IDs |
| 04 · [Title and keyword screening](04_title-and-keyword/) | [Screening decisions](04_title-and-keyword/title-and-keyword-screening.xlsx) | 137 candidates, including 41 with a review note and 96 with a blank note |
| 05 · [Snowballing](05_snowballing/) | [Candidate list](05_snowballing/snowballing-candidates.xlsx) | 7 listed candidates. The final list contains 8 titles from this source |
| 06 · [Full-text review and classification](06_full-text/) | [Included studies](06_full-text/included-studies.xlsx) · [Classification](06_full-text/study-classification.xlsx) · [Codebook](06_full-text/classification-codebook.txt) | 98 database records and 8 snowballing records |

## Search coverage

The target cut-off was **31 October 2026**. The counts refer to saved records. Each database guide documents the search fields, filters and query groups. File dates can reflect collection after the cut-off.

| Database and search guide | Saved | After within-database deduplication | Search method |
|---|---:|---:|---|
| [Google Scholar](01_database-search/01_Google_Scholar/) | 2,559 | 1,934 | Publish or Perish, up to 200 results per query, years 0–2026 |
| [ACM Digital Library](01_database-search/02_ACM/) | 1,601 | 632 | Full-Text Collection, publication date check |
| [IEEE Xplore](01_database-search/03_IEEE/) | 154 | 81 | All / All Metadata, year selector starts at 2018 |
| [SpringerLink](01_database-search/04_SpringerLink/) | 333 | 107 | Site-wide search, year filter 2016–2026 |
| [ScienceDirect](01_database-search/05_ScienceDirect/) | 344 | 154 | Quick Search, including 7 records beyond the cut-off |
| [arXiv](01_database-search/06_arXiv/) | 44 | 31 | All fields, submission dates from 1 January 2016 through 31 October 2026 |
| **Total** | **5,035** | **2,939** | |

## How to trace a study

1. Open the final list and look up the title in column F. For a database record, use the ID in column A to find the matching row in column B of the screening and cross-database workbooks.
2. In the cross-database workbook, inspect `合并来源数据库` (databases), `合并来源文件` (source files) and `合并记录ID清单` (source IDs). Search [the filename map](filename-map.csv) for an original filename to find its current English path. The workbooks preserve the original field names and source references.
3. For example, `M000001` belongs to group `G000001`. Its source list points to Google Scholar and ACM. Use query `C01` in each database folder to compare the exports and screenshots.
4. For rows marked `snowrolling` in column D, use the title to match records. These rows have no database ID. Counting IDs alone omits eight studies.

## Limits of the evidence

- **Cross-database coverage.** The [group breakdown](03_cross-database/README.md) documents 248 merges. The available provenance leaves 566 of the 2,939 upstream records unaccounted for. The files do not establish why they are absent.
- **Screening decisions.** The screening workbook covers the 137 shortlisted candidates. The final list includes all 96 rows with a blank `删除原因` field and two annotated rows, `M000009` and `M000093`.
- **Snowballing.** The [candidate comparison](05_snowballing/README.md) identifies the additional title in the final workbooks. The package has no separate full-text exclusion log or quality scores.

When citing these data, include the [repository](https://github.com/KKAK-F/MT4AUS-Survey-Evidence), the revision used and the relevant stage so readers can reproduce the counts.
