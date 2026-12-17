# MT4AUS 综述证据包

[English](README.md) · 简体中文

本仓库收录了**自主与无人系统蜕变测试**综述的文献检索、筛选和分类证据。六个数据库共保存 **5,035 条记录**。[included-studies.xlsx](06_full-text/included-studies.xlsx) 与 [study-classification.xlsx](06_full-text/study-classification.xlsx) 包含相同的 **106 个不同题名**。

## 检索与筛选流程

| 阶段 | 证据 | 文件中的记录 |
|---|---|---|
| 01 · [数据库检索](01_database-search/README.zh-CN.md) | 原始导出、截图、六份分库汇总表 | 每库 13 组，共检索 78 次，保存 5,035 条 |
| 02 · [库内去重](02_within-database/README.zh-CN.md) | 每库一份去重表 | 去除 2,096 条重复记录，剩余 2,939 条 |
| 03 · [跨库去重](03_cross-database/README.zh-CN.md) | [cross-database-deduplication.xlsx](03_cross-database/cross-database-deduplication.xlsx) | 保留 2,125 组，可追溯到 2,373 个来源编号 |
| 04 · [题名与关键词初筛](04_title-and-keyword/README.zh-CN.md) | [title-and-keyword-screening.xlsx](04_title-and-keyword/title-and-keyword-screening.xlsx) · [full_text_and_note.xlsx](06_full-text/full_text_and_note.xlsx) | 137 条候选，其中 41 条有评审备注，96 条备注为空 |
| 05 · [滚雪球检索](05_snowballing/README.zh-CN.md) | [snowballing-candidates.xlsx](05_snowballing/snowballing-candidates.xlsx) | 候选表现有 7 条，最终清单有 8 条标为雪球来源 |
| 06 · [全文评审与分类](06_full-text/README.zh-CN.md) | [included-studies.xlsx](06_full-text/included-studies.xlsx) · [study-classification.xlsx](06_full-text/study-classification.xlsx) · [分类代码表](06_full-text/classification-codebook.txt) | 数据库来源 98 条，雪球来源 8 条 |

## 检索范围

目标截止日为 **2026 年 10 月 31 日**。下表统计实际保存的记录。点击数据库名称可查看检索字段、筛选条件和各组明细。文件名中的日期可能是截止日之后的采集日期。

| 数据库及检索说明 | 原始保存 | 库内去重后 | 检索方式 |
|---|---:|---:|---|
| [Google Scholar](01_database-search/01_Google_Scholar/README.zh-CN.md) | 2,559 | 1,934 | Publish or Perish，年份框为 0–2026，每组最多保存 200 条 |
| [ACM Digital Library](01_database-search/02_ACM/README.zh-CN.md) | 1,601 | 632 | Full-Text Collection，核对发表日期 |
| [IEEE Xplore](01_database-search/03_IEEE/README.zh-CN.md) | 154 | 81 | All / All Metadata，年份控件最早可选 2018 年 |
| [SpringerLink](01_database-search/04_SpringerLink/README.zh-CN.md) | 333 | 107 | 全站检索，按年份限定为 2016–2026 年 |
| [ScienceDirect](01_database-search/05_ScienceDirect/README.zh-CN.md) | 344 | 154 | Quick Search，保存结果含 7 条超期记录 |
| [arXiv](01_database-search/06_arXiv/README.zh-CN.md) | 44 | 31 | 全字段检索，提交日期限定为 2016 年 1 月 1 日至 2026 年 10 月 31 日 |
| **合计** | **5,035** | **2,939** | |

## 如何回查一篇论文

1. 在 `included-studies.xlsx` 的 F 列查找 `Title`。数据库来源的论文在 A 列有 `Merged Record ID`，可用它查询 `title-and-keyword-screening.xlsx` 的 A 列与 `cross-database-deduplication.xlsx` 的 B 列。
2. 查看 `cross-database-deduplication.xlsx` 的 `Merged Source Databases`、`Merged Source Files` 和 `Merged Record ID List`。工作簿保留了原始列名和来源文件名。在[新旧文件名对照表](filename-map.csv)中搜索原文件名，即可定位当前英文路径。
3. 例如，`M000001` 属于 `G000001` 组，来源为 Google Scholar 和 ACM。进入这两个库的目录，按 `C01` 查找导出文件和对应截图即可交叉核对。
4. D 列 `Source File` 标有 `snowrolling` 的记录没有数据库编号，需按题名匹配。只统计 A 列编号会漏掉 8 篇论文。

## 证据范围与统计差异

- **跨库来源**。[分组明细](03_cross-database/README.zh-CN.md)可以核实合并了 248 条重复记录。上游 2,939 条记录中另有 566 条未在跨库来源清单中体现，现有文件没有说明原因。
- **初筛判断**。`title-and-keyword-screening.xlsx` 仅覆盖进入候选集的 137 条记录。`included-studies.xlsx` 包含 [full_text_and_note.xlsx](06_full-text/full_text_and_note.xlsx) 中 `Exclusion Reason` 为空的全部 96 条，以及有备注的 `M000009` 和 `M000093`。
- **雪球来源**。[候选表对照说明](05_snowballing/README.zh-CN.md)列出了最终表多出的题名。包内没有单独的全文排除日志或质量评分表。

引用数据时，请注明[仓库地址](https://github.com/KKAK-F/MT4AUS-Survey-Evidence)、所用版本和统计阶段，方便读者复核。
