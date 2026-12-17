# 04 · 题名与关键词初筛

[English](README.md) · [跨库去重](../03_cross-database/README.zh-CN.md) · [滚雪球检索](../05_snowballing/README.zh-CN.md)

[title-and-keyword-screening.xlsx](title-and-keyword-screening.xlsx) 根据题名、关键词和文献类型列出 **137 条候选记录**。全部编号都能在 [cross-database-deduplication.xlsx](../03_cross-database/cross-database-deduplication.xlsx) 中找到。其余 1,988 条记录在此表中没有逐条判定说明。

`Summary Data` 第 5 行为表头。A 列为 `Merged Record ID`，F 列为 `Title`，G 列为 `Title Chinese Translation`，H 列为 `Keywords`。[full_text_and_note.xlsx](../06_full-text/full_text_and_note.xlsx) 的 A 列 `Exclusion Reason` 有 41 条备注，另有 96 条为空。

[included-studies.xlsx](../06_full-text/included-studies.xlsx) 包含上述 96 条空白记录，以及有备注的 `M000009` 和 `M000093`。仅按空白备注筛选会漏掉这两篇。
