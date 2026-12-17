# 03 · Cross-database deduplication

[中文](README.zh-CN.md) · [Within-database results](../02_within-database/) · [Title and keyword screening](../04_title-and-keyword/)

The [merged workbook](cross-database-deduplication.xlsx) has one retained row for each of **2,125 groups**. In `汇总数据`, use row 5 as the header and count nonblank IDs in column B from row 6. The sheet also contains empty rows.

| Source records per group | Groups | Source IDs | Duplicates merged |
|---:|---:|---:|---:|
| 1 | 1,904 | 1,904 | 0 |
| 2 | 194 | 388 | 194 |
| 3 | 27 | 81 | 54 |
| **Total** | **2,125** | **2,373** | **248** |

Use `库间去重键` for the normalized title, `库间重复组ID` for the group and `库间重复记录数` for the group size. Column U (`合并记录ID清单`) lists the source IDs. For example, group `G000001` combines `M000001` and `M001999`.

Of the 2,939 records in the six preceding workbooks, 566 are absent from the provenance counts. Google Scholar contributes 1,369 IDs compared with 1,934 upstream, and SpringerLink contributes 106 compared with 107. The remaining four database counts agree. The reason for this discrepancy is undocumented.
