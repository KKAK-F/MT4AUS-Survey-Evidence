# 05 ScienceDirect

> 中文版：[README.zh-CN.md](README.zh-CN.md)

ScienceDirect yields **12 searches with results, 344 records** (C05 returned nothing and has no result file). Searches used `Quick Search` with boolean queries simplified to fit the site's limit:

- C01–C06: `("metamorphic testing" OR "metamorphic relation" OR "metamorphic relations" OR metamorphic) AND (topic terms)`
- S01–S05, S03b: `metamorphic AND ("autonomous vehicle" OR "unmanned system" OR "mobile robot") AND (topic terms)`
- E00: `("metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing")`

## Files

| File | Description |
|---|---|
| 12 `…_结果表_…csv` | 11-column table: `序号, 论文标题, 作者, 发表年份, 出版日期（RIS原始字段）, DOI, 原始链接, 刊物/来源, 文献类型, 截至2026-10-31纳入范围, 备注` |
| 12 `.ris` | Native RIS export from the site, record-for-record with the CSVs (`TY  -` count = CSV row count) |
| `screenshots/` | 13 result-page screenshots plus a screenshot index |

## Per-search details

| ID | Topic | Records | RIS | Note |
|---|---|---:|---|---|
| C01 | Autonomous driving | 72 | 72 | 2 records post-date the cut-off; counted as saved |
| C02 | UAV | 26 | 26 | — |
| C03 | Unmanned ground systems | 7 | 7 | — |
| C04 | Autonomous underwater systems | 1 | 1 | — |
| C05 | Embodied agents | **0** | — | zero hits, no result file (re-checked on 2026-11-30) |
| C06 | Unmanned systems and swarms | 25 | 25 | — |
| S01 | Planning and prediction | 35 | 35 | — |
| S02 | Navigation and localisation | 76 | 76 | 1 record published 2026-12-01, flagged as out of range in the CSV |
| S03a | Perception (1) | 38 | 38 | 1 record post-dates the cut-off |
| S03b | Perception (2) | 1 | 1 | — |
| S04 | LiDAR and fusion | 30 | 30 | — |
| S05 | Control and end-to-end | 27 | 27 | — |
| E00 | Method variants | 6 | 6 | 1 record post-dates the cut-off |
| | **Total** | **344** | **344** | |

## Two figures: 344 and 337

Seven records in this database **post-date 2026-10-31** yet remain in the raw results, so the package carries two numbers:

- **344** = records saved (including the 7 late ones); the search log and the package total of 5035 use this figure.
- **337** = records within the time window; using 337, the package total becomes 5028.

The 7 are flagged in the `截至2026-10-31纳入范围` and `备注` columns. Located so far: C01 2, S02 1, S03a 1, E00 1. **No raw row is deleted**; both figures are kept and the final choice is still open (see the caveats in the root README).

## About the C05 gap

C05 (embodied agents) returns 0 hits on ScienceDirect, so this folder has a C05 screenshot but no C05 CSV / RIS. This is not a delivery gap: the log leaves its hit count empty and notes "0 hits, no CSV", and a re-check on 2026-11-30 confirmed it.

## Next

Within-database deduplication: [05_ScienceDirect_deduplicated.xlsx](../../02_within-database/05_ScienceDirect_deduplicated.xlsx) (344 → 154).
