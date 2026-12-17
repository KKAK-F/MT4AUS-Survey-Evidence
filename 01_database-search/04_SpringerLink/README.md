# 04 SpringerLink

> 中文版：[README.zh-CN.md](README.zh-CN.md)

SpringerLink contributes **13 searches, 333 records**. Searching used the site-wide search box with `("metamorphic testing" OR "metamorphic relation") AND ("autonomous vehicle" OR "autonomous driving" OR …shared prefix block…) AND (topic terms)`. The year filter runs 2016–2026 because the site filters by year only, not to the day; 2026 records were checked one by one against the page date or Crossref.

## Files

| File | Description |
|---|---|
| 13 CSVs | 11-column table: `数据库, 检索编号, 结果序号, 论文标题, 作者, 发表日期或年份, DOI, 原始链接, 结果页码, 摘要片段, 原始页面文件` |
| 17 `xx_raw-page_NN.html` | Result-page HTML snapshots covering C01 (5 pages), C02 (2), C03, C04, C05, S01, S02 (4), S04 (2) |
| `screenshots/` | 13 result-page screenshots |

## Per-search details

| ID | Topic | Records | Collection method | HTML pages |
|---|---|---:|---|---:|
| C01 | Autonomous driving | 88 | page transcription | 5 |
| C02 | UAV | 24 | page transcription | 2 |
| C03 | Unmanned ground systems | 9 | page transcription | 1 |
| C04 | Autonomous underwater systems | 2 | page transcription | 1 |
| C05 | Embodied agents | 2 | page transcription | 1 |
| C06 | Unmanned systems and swarms | 23 | **native export** | — |
| S01 | Planning and prediction | 15 | page transcription | 1 |
| S02 | Navigation and localisation | 68 | **native export** | 4 |
| S03a | Perception (1) | 46 | **native export** | — |
| S03b | Perception (2) | 6 | **native export** | — |
| S04 | LiDAR and fusion | 23 | page transcription | 2 |
| S05 | Control and end-to-end | 17 | **native export** | — |
| E00 | Method variants | 10 | **native export** | — |
| | **Total** | **333** | 6 native exports (170) + 7 transcriptions (163) | 17 |

## Characteristics of this database

1. **Two data paths.** Six searches have native site exports (column names as on the site); seven are unified 11-column transcriptions. To parse in bulk, split by filename: files containing 「原生导出」 are native, those containing 「已获取」or「检索结果」 are transcriptions.
2. **All 2026 records were date-checked individually and none is late**: C02 4, C03 1, C04 1, C05 1, C06 6, S01 3, S02 16, S03a 11, S03b 2, S04 3, S05 9, E00 1 (C01 already excluded anything from 2026-11-01 onwards during transcription).
3. **HTML snapshots do not equal record counts.** They are saved per page and only some searches have them; three of them ([S02_raw-page_02.html](S02_raw-page_02.html), [S02_raw-page_03.html](S02_raw-page_03.html), [S02_raw-page_04.html](S02_raw-page_04.html)) are about 3 KB each — incomplete placeholder responses — so S02's 68 records rest on the native export and the result-page screenshot.
4. **No late records in this database**, so 333 = page hits = saved, with no hit-vs-saved gap.

## Next

Within-database deduplication: [04_SpringerLink_deduplicated.xlsx](../../02_within-database/04_SpringerLink_deduplicated.xlsx) (333 → 107).
