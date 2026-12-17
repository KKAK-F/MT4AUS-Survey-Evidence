# 06 · 全文评审与分类

[English](README.md) · [滚雪球检索](../05_snowballing/README.zh-CN.md) · [返回总览](../README.zh-CN.md)

[full_text_and_note.xlsx](full_text_and_note.xlsx) 记录了对 [04 阶段题名与关键词初筛](../04_title-and-keyword/title-and-keyword-screening.xlsx)选出的 **137 篇候选论文**进行全文评审的结果。经全文阅读后未保留的论文，其排除原因记录在第一列（A 列 `Exclusion Reason`）。

[included-studies.xlsx](included-studies.xlsx) 和 [study-classification.xlsx](study-classification.xlsx) 均含 **106 个不同题名**，排列顺序一致。两表的表头都在第 4 行，从第 5 行起统计 F 列非空 `Title` 即可复核。

| 行号 | 来源 | 匹配方式 | 数量 |
|---|---|---|---:|
| 5–102 | Google Scholar 56 条，IEEE Xplore 42 条 | A 列 `Merged Record ID` | 98 |
| 103–110 | 滚雪球检索 | D 列 `Source File` 的 `snowrolling` 标记与 F 列 `Title` | 8 |

`study-classification.xlsx` 的 H–K 列依次记录 `Target Moduels and Testing levels`、`MR Generation Technique`、`Generation Method` 和 `MT Role`。[分类代码表](classification-codebook.txt)解释了模块、技术和作用层级的标签。

