# 03 · 跨库去重

[English](README.md) · [库内去重](../02_within-database/README.zh-CN.md) · [题名与关键词初筛](../04_title-and-keyword/README.zh-CN.md)

[cross-database-deduplication.xlsx](cross-database-deduplication.xlsx) 按组保留记录，**共 2,125 组**。`Summary Data` 第 5 行是表头，从第 6 行起统计 B 列非空 `Merged Record ID`，跳过空行。

| 每组来源记录数 | 组数 | 来源编号数 | 合并重复数 |
|---:|---:|---:|---:|
| 1 | 1,904 | 1,904 | 0 |
| 2 | 194 | 388 | 194 |
| 3 | 27 | 81 | 54 |
| **合计** | **2,125** | **2,373** | **248** |

`Cross-DB Dedup Key` 是归一化题名，`Cross-DB Duplicate Group ID` 标识分组，`Cross-DB Duplicate Record Count` 给出组内来源条数。U 列 `Merged Record ID List` 列出各来源编号。例如，`G000001` 组合并了 `M000001` 和 `M001999`。

