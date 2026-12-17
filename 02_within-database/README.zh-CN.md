# 02 · 库内去重

[English](README.md) · [上一步，数据库检索](../01_database-search/README.zh-CN.md) · [下一步，跨库去重](../03_cross-database/README.zh-CN.md)

同一篇论文可能出现在同一数据库的多个检索组中。本阶段在各库内部统一题名的大小写、标点和空格后判重。表中没有单独记录 DOI 比对或出版版本判断。

| 数据库 | 保存 | 去除 | 保留 |
|---|---:|---:|---:|
| [Google Scholar](01_Google_Scholar_deduplicated.xlsx) | 2,559 | 625 | 1,934 |
| [ACM Digital Library](02_ACM_deduplicated.xlsx) | 1,601 | 969 | 632 |
| [IEEE Xplore](03_IEEE_deduplicated.xlsx) | 154 | 73 | 81 |
| [SpringerLink](04_SpringerLink_deduplicated.xlsx) | 333 | 226 | 107 |
| [ScienceDirect](05_ScienceDirect_deduplicated.xlsx) | 344 | 190 | 154 |
| [arXiv](06_arXiv_deduplicated.xlsx) | 44 | 13 | 31 |
| **合计** | **5,035** | **2,096** | **2,939** |

`Summary Data` 工作表第 5 行为表头，第 6 行起为保留记录。如需核对某条重复记录，可按 `Query Batch` 和 `Source File` 回查[原始导出](../01_database-search/README.zh-CN.md)，比对各组题名。[文件名对照表](../filename-map.csv)可将来源文件原名对应到当前路径。
