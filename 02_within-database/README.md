# 02 · Within-database deduplication

[中文](README.zh-CN.md) · [Previous step – database search](../01_database-search/README.md) · [Next step – cross-database deduplication](../03_cross-database/README.md)

A paper can appear in several query groups within a database. At this stage, titles are compared within each database after normalizing case, punctuation and spacing. The workbooks do not record separate checks for DOIs or publication versions.

| Database | Saved | Removed | Retained |
|---|---:|---:|---:|
| [Google Scholar](01_Google_Scholar_deduplicated.xlsx) | 2,559 | 625 | 1,934 |
| [ACM Digital Library](02_ACM_deduplicated.xlsx) | 1,601 | 969 | 632 |
| [IEEE Xplore](03_IEEE_deduplicated.xlsx) | 154 | 73 | 81 |
| [SpringerLink](04_SpringerLink_deduplicated.xlsx) | 333 | 226 | 107 |
| [ScienceDirect](05_ScienceDirect_deduplicated.xlsx) | 344 | 190 | 154 |
| [arXiv](06_arXiv_deduplicated.xlsx) | 44 | 13 | 31 |
| **Total** | **5,035** | **2,096** | **2,939** |

On the `Summary Data` worksheet, row 5 contains the headers and retained records start in row 6. To check a duplicate, use `Query Batch` and `Source File` to locate the [original exports](../01_database-search/README.md) and compare titles across groups. The [filename map](../filename-map.csv) matches original filenames to their current paths.
