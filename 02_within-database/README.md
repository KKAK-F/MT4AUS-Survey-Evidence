# 02 · Within-database deduplication

[中文](README.zh-CN.md) · [Previous: database search](../01_database-search/) · [Next: cross-database deduplication](../03_cross-database/)

A paper can appear in several of the 13 query groups for one database. This stage compares normalized titles within each database. Case, punctuation and spacing are normalized. No separate DOI or publication-version check is recorded here.

| Database | Saved | Removed | Retained |
|---|---:|---:|---:|
| [Google Scholar](01_Google_Scholar_deduplicated.xlsx) | 2,559 | 625 | 1,934 |
| [ACM Digital Library](02_ACM_deduplicated.xlsx) | 1,601 | 969 | 632 |
| [IEEE Xplore](03_IEEE_deduplicated.xlsx) | 154 | 73 | 81 |
| [SpringerLink](04_SpringerLink_deduplicated.xlsx) | 333 | 226 | 107 |
| [ScienceDirect](05_ScienceDirect_deduplicated.xlsx) | 344 | 190 | 154 |
| [arXiv](06_arXiv_deduplicated.xlsx) | 44 | 13 | 31 |
| **Total** | **5,035** | **2,096** | **2,939** |

The `汇总数据` sheets have headers in row 5 and records from row 6. Each workbook contains the retained rows. To review a duplicate, compare its title across the [raw exports](../01_database-search/) using `检索批次` (query ID) and `来源文件` (original filename). The [filename map](../filename-map.csv) resolves original names to current paths.
