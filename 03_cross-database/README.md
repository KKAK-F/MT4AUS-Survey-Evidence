# 03 · Cross-database deduplication

[中文](README.zh-CN.md) · [Within-database results](../02_within-database/README.md) · [Title and keyword screening](../04_title-and-keyword/README.md)

[cross-database-deduplication.xlsx](cross-database-deduplication.xlsx) retains records in **2,125 groups**. On `Summary Data`, row 5 contains the headers. Starting in row 6, count nonblank `Merged Record ID` values in column B, skipping empty rows.

| Source records per group | Groups | Source IDs | Duplicates merged |
|---:|---:|---:|---:|
| 1 | 1,904 | 1,904 | 0 |
| 2 | 194 | 388 | 194 |
| 3 | 27 | 81 | 54 |
| **Total** | **2,125** | **2,373** | **248** |

`Cross-DB Dedup Key` contains the normalized title. `Cross-DB Duplicate Group ID` identifies the group, and `Cross-DB Duplicate Record Count` gives the number of source records in it. Column U (`Merged Record ID List`) lists the source IDs. For example, group `G000001` combines `M000001` and `M001999`.
