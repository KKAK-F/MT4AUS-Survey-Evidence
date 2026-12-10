# 01 Google Scholar — interface screenshots (screenshots)

> 中文版：[README.zh-CN.md](README.zh-CN.md)

13 PoP interface screenshots, one per search, matching the 13 raw CSVs in `../`. They are **process evidence**, not a data source.

## Files

| ID | Screenshot | Papers shown |
|---|---|---:|
| C01 | `GS_C01_自动驾驶_PoP界面证据_2026-11-30.png` | 200 |
| C02 | `GS_C02_无人机_PoP检索证据_2026-11-30.png` | 200 |
| C03 | `GS_C03_无人地面系统_PoP界面证据_2026-11-30.png` | 200 |
| C04 | `GS_C04_自主水下系统_PoP界面证据_2026-11-30.png` | 200 |
| C05 | `GS_C05_具身智能体_PoP界面证据_2026-11-30.png` | 200 |
| C06 | `GS_C06_无人系统与集群_PoP界面证据_2026-11-30.png` | 200 |
| S01 | `GS_S01_规划任务_PoP界面证据_2026-11-30.png` | 200 |
| S02 | `GS_S02_导航定位_PoP界面证据_2026-11-30.png` | 200 |
| S03a | `GS_S03a_感知识别_PoP界面证据_2026-11-30.png` | 200 |
| S03b | `GS_S03b_交通标志识别_PoP界面证据_2026-11-30.png` | 159 |
| S04 | `GS_S04_传感器_PoP界面证据_2026-11-30.jpg` | 200 |
| S05 | `GS_S05_运动控制_PoP界面证据_2026-11-30.png` | 200 |
| E00 | `GS_E00_方法补漏_PoP界面证据_a_2026-11-30.png` | 200 |

Two companion notes:

- `GS_PoP界面截图_索引_2026-11-30.md` — per-search cross-reference (Papers on screen vs CSV rows), direct support for the three caveats, notes on query wording differences, and why two screenshots were excluded.
- `GS_PoP检索词提取_2026-12-07.md` — the 13 Keywords boxes transcribed verbatim from the screenshots, for comparison against the registered queries in `00_检索日志.xlsx`.

## What these prove, and what they do not

**They prove:** which Keywords string each group used, that the year box was `Years 0 – 2026`, that the cap was `Maximum results 200`, how many records were saved (12 × 200 + 159 = 2559), that `Search date` clusters on 2026-11-24–11-25 (C02 on 11-30 after a re-run), and that the citation-metrics publication years start well before 2016 — which is why 658 pre-2016 records exist in the package.

**They do not prove** Google Scholar's page-level hit total. There is no `About N results` in these captures, so the search log's page-hits column cannot be filled from them, and 200 / 159 must not be treated as that number.

## Two things left on record

- **Two excluded screenshots** (`GS_E00_…_b_…` and the pre-rerun `GS_C02_` batch) were moved out of the formal evidence set under the rule "one screenshot per query/result batch"; they were not deleted, and section 5 of the index explains why.
- **Wording differences:** in a few groups the visible text differs slightly from the registered query (C06 `"swarm robots"` vs `"swarm robotics"`, C03 `"grounded mobile robot"`, hyphenation in S03b). Section 4 of the index records each as "to be checked at full magnification"; no registered query or result file was modified in this round.
