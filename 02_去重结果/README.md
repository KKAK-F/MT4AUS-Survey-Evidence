# 02 Deduplication and screening

> 中文版：[README.zh-CN.md](README.zh-CN.md)

This folder takes the 5035 raw hits from `01_六库原始结果与截图/` through **within-database deduplication → cross-database deduplication → title/keyword screening**, and adds a snowballing candidate pool. Each stage is a separate file, so any one of them can be checked without touching the upstream data.

## Count chain

| Step | File | In → out |
|---|---|---:|
| Within-database | `01_Google_Scholar_汇总_去重.xlsx` | 2559 → 1934 |
| Within-database | `02_ACM_汇总_去重.xlsx` | 1601 → 632 |
| Within-database | `03_IEEE_汇总_去重.xlsx` | 154 → 81 |
| Within-database | `04_SpringerLink_汇总_去重.xlsx` | 333 → 107 |
| Within-database | `05_ScienceDirect_汇总_去重.xlsx` | 344 → 154 |
| Within-database | `06_arXiv_汇总_去重.xlsx` | 44 → 31 |
| **Subtotal** | | **5035 → 2939** (2096 removed) |
| Cross-database | `07_六库库间去重_汇总.xlsx` | **2939 → 2125** (814 merged) |
| Screening | `08_题目关键词初筛_测试与AUS相关.xlsx` | **137** candidates out of 2125; 41 marked for removal, 96 retained |
| Snowballing | `09_snowrolling.xlsx` | **8** papers missing from the screening sheet |

## Files

### 01–06 within-database deduplication

One workbook per database, in the same layout as the per-database aggregates in `01_六库原始结果与截图/` (rows 1–4 title/blank, row 5 header, records from row 6), but **only the unique rows survive**. Consequently:

- record count = total rows − 5;
- deduplication targets the same paper appearing in **several topic groups of the same database** (the 13 groups' terms overlap, so a paper often hits two or three groups);
- these workbooks **carry no dedup-key column** (unlike `07`, which lets you reconstruct every merge); the criterion is a normalised title (lower-cased, punctuation stripped, whitespace collapsed). To find out why a specific record was merged away, go back to the per-search file under `01_六库原始结果与截图/` and search by title.

### 07 cross-database deduplication

`07_六库库间去重_汇总.xlsx` merges the 2939 within-database unique records **across databases**, leaving 2125. Besides each database's original columns (prefixed by database, e.g. `Google Scholar | Title`) it adds 8 evidence columns:

| Column | Meaning |
|---|---|
| `库间去重依据` | Field used for matching (title) |
| `库间去重键` | The normalised title string |
| `库间重复组ID` | Duplicate-group ID, e.g. `G000001` |
| `库间重复记录数` | Records in the group (2 = one merge) |
| `库间保留` | Whether this is the kept record of the group (`是` / empty) |
| `合并来源数据库` / `合并来源文件` / `合并记录ID清单` | Where the merged-away records came from, e.g. `M000001; M001999` |

So all rows sharing one `库间重复组ID` are the full evidence of "the same paper captured by two databases": the kept row is flagged `是`, and the other rows' `合并记录ID清单` points to it.

### 08 title/keyword screening

`08_题目关键词初筛_测试与AUS相关.xlsx` draws **137** candidates related to "MT × AUS" out of the 2125, and gives each one:

- `删除原因`: human judgement — 41 rows filled, 96 empty (empty = retained). Reason types include `不是MT` (not MT, 15), `不是AUS` / `对象不是AUS` / `无关AUS` (9), `无法下载` (cannot download, 4), `论文质量差` / `我感觉质量不算好，请师兄判断一下` (poor quality, 4), plus `有正式版本，这是arkiv`, `综述`, `fuzzing`, `进化算法`, `没有蜕变 ME`, `潮汐分析预测软件`, and others;
- `标题中文翻译` and `关键词`: Chinese annotations prepared for classification — the translations are the compiler's, not taken from the source;
- all other columns come from `07`, so any row traces back to a specific database record.

Candidate sources: Google Scholar 93, IEEE Xplore 42, ACM 2. **Note that 137 is not a screening result over all 2125** — this stage only pulls out candidates for review; the 1988 records not in `08` are treated as irrelevant at title/keyword level.

### 09 snowballing candidate pool

`09_snowrolling.xlsx` holds the papers present in the 2026-09-22 manual list but absent from the screening sheet, as seeds for forward/backward snowballing:

- sheet `snowrolling`: 8 candidates, 13 columns (title, Chinese translation, authors, year, venue, DOI, link, OpenAlex citation count, MT label, rationale, summary, notes);
- sheet `说明`: the full account of the comparison and metadata sources — set A is the 98 papers of the 09-22 list, set B the 137 screening candidates; exact match after title normalisation, weak-match threshold 0.93; 90 of the 98 were already in B, and the remaining 8 form this sheet; metadata from OpenAlex (accepted at title similarity ≥ 0.90), citation counts as of 2026-12-10;
- one chain is still open: row 76 of the 09-22 list (UAV object-detection fuzzing, ICAS 2024) has no OpenAlex record and no DOI, left blank for manual completion.

## From 2125 to the final 97

The 137 candidates in `08` converge to 97 final papers (`../10_最终结果.xlsx`, `../10_论文分类.xlsx`, with identical record IDs). Between the final set and the 96 retained rows of `08` there are **3 record-level differences**, all boundary calls made by hand:

- `M000001` (Metamorphic fuzz testing of autonomous vehicles) did not make the final set;
- `M000009` (DeepRoad, arXiv version, marked `有正式版本，这是arkiv` in `08`) is in the final set;
- `M000093` (Search-Based Metamorphic Testing of Vision-Language Models in Autonomous Underwater…, marked `水下AUS！！！！2026` in `08`) is in the final set.

The reasons are not fully recorded in the tables; the final set is authoritative record by record. These three boundary calls are worth confirming once more before submission.

## Notes

1. **Neither deduplication level merges versions.** An arXiv preprint and the published paper count as two records, with version judgement deferred to the `删除原因` column, so that information cannot be irreversibly lost during deduplication.
2. **Deduplication uses titles only, not DOIs.** Extremes are therefore possible — the same paper surviving because its title is spelled differently, or different papers merged because their titles coincide. The duplicate-group columns in `07` allow group-by-group review.
3. **No upstream file is deleted at this stage.** All 5035 raw records and all 2939 within-database unique records remain; the 2125 is a merged view layered on top.
