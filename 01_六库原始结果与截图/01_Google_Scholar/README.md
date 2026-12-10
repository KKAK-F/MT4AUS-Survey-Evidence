# 01 Google Scholar (Publish or Perish)

> 中文版：[README.zh-CN.md](README.zh-CN.md)

Google Scholar was searched with **Harzing's Publish or Perish 8.20.5889.9811 (Windows GUI)**: 13 searches, **2559 records** — the largest source in the package. Queries use **bare terms** (`metamorphic` unquoted, topic terms OR-joined), with `Years 0 – 2026` and `Maximum results 200`.

## Files

| File / folder | Description |
|---|---|
| `C01_自动驾驶.csv` … `E00_方法补漏.csv` (13) | Native PoP exports, 26 columns: `Cites, Authors, Title, Year, Source, Publisher, ArticleURL, CitesURL, GSRank, QueryDate, Type, DOI, ISSN, CitationURL, Volume, Issue, StartPage, EndPage, ECC, CitesPerYear, CitesPerAuthor, AuthorCount, Age, Abstract, FullTextURL, RelatedURL` |
| `pop_export/` | 13 `.pxa` sessions (reopenable in PoP) plus `pop_export.zip` |
| `screenshots/` | 13 PoP interface screenshots, plus a screenshot index and a query-extraction note |

## Per-search details

| ID | Topic | Keywords (topic terms, excerpt) | Records | Labelled 2026 only |
|---|---|---|---:|---:|
| C01 | Autonomous driving | `"autonomous driving" OR "automated driving" OR "self-driving" OR "autonomous vehicle"(s) OR "driverless vehicle"(s)` | 200 | 30 |
| C02 | UAV | `UAV OR UAVs OR drone OR drones OR "unmanned aerial vehicle"(s) OR "uncrewed aerial vehicle"(s)` | 200 | 30 |
| C03 | Unmanned ground systems | `UGV OR UGVs OR "unmanned ground vehicle"(s) OR "mobile robot"(s) OR "autonomous robot"(s) OR "delivery robot"(s)` | 200 | 15 |
| C04 | Autonomous underwater systems | `AUV OR AUVs OR "autonomous underwater vehicle"(s) OR "unmanned underwater vehicle"(s)` | 200 | 9 |
| C05 | Embodied agents | `"embodied agent"(s) OR "embodied AI" OR "embodied intelligence" OR "vision-language-action" OR "robotic manipulation"` | 200 | 61 |
| C06 | Unmanned systems and swarms | `"unmanned system"(s) OR "autonomous system"(s) OR "robot swarm"(s) OR "swarm robotics"` | 200 | 32 |
| S01 | Planning and prediction | `"task planning" OR "path planning" OR "trajectory planning" OR "motion planning" OR "trajectory prediction"` | 200 | 16 |
| S02 | Navigation and localisation | `navigation OR SLAM OR localization OR localisation OR "route planning"` | 200 | 1 |
| S03a | Perception (1) | `"image classification" OR "object detection" OR "object recognition" OR "semantic segmentation" OR "lane detection"` | 200 | 24 |
| S03b | Perception (2) | `"traffic sign recognition" OR "traffic-sign recognition" OR "traffic light recognition" OR "traffic-light recognition"` | **159** | 28 |
| S04 | LiDAR and fusion | `LiDAR OR "point cloud"(s) OR "sensor fusion" OR "multi-sensor fusion" OR "multisensor fusion"` | 200 | 19 |
| S05 | Control and end-to-end | `"motion control" OR "vehicle control" OR "robot control" OR "flight control" OR "end-to-end driving"` | 200 | 15 |
| E00 | Method variants | `"metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing"` (no leading `metamorphic`) | 200 | 23 |
| | **Total** | | **2559** | **303** |

12 × 200 + 159 = 2559. E00 is the only group without a leading `metamorphic`, added to catch method-name variants.

## How to read this database

1. **2559 means "records actually saved (not deduplicated)".** Every group hits PoP's 200 cap (S03b naturally returned 159), so the figure is neither the database total nor "hits within 2016-01-01 – 2026-10-31".
2. **The window is Years 0–2026**, with no start year. The 2559 therefore include 658 records older than 2016 and 79 with an empty year; both are kept as delivered, with no row-level exclusion.
3. **The 303 records labelled only 2026 have a separate verification track**: `00_GS_2026_原始记录日期核验表_行级303条.csv` at the root gives, per row, the evidence source, evidence date and verification outcome, with 21 rows (17 titles) marked "cannot verify". The CSVs here match those 303 rows; verification does not alter any original row.
4. **There is no page-level hit count.** PoP reports only `Papers`, so the page-hits column in `00_检索日志.xlsx` is left empty for GS — do **not** use 200 / 159 as a proxy.
5. **Bare `metamorphic` plus full-field matching pulls in homonym noise** (geology's "metamorphic rock", reconfigurable hardware, and so on). These are genuine query hits, not data-entry errors; relevance judgement belongs to the screening stage, so everything is kept verbatim here.

## Next

`../02_ACM` … `../06_arXiv` cover the other five databases; deduplication starts at `../../02_去重结果/01_Google_Scholar_汇总_去重.xlsx` (2559 → 1934).
