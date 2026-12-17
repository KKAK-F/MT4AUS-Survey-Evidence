# 02 ACM Digital Library

> 中文版：[README.zh-CN.md](README.zh-CN.md)

ACM contributes **13 searches, 1601 records**. The field was `All` (ACM Full-Text Collection) with the site's year filter `AfterYear=2016 & BeforeYear=2026`, followed by a per-record check against `Published` for the 2026-10-31 cut-off. The query is `("metamorphic testing" OR "metamorphic relation") AND (topic terms)`.

## Files

| File | Description |
|---|---|
| `ACM_C01_…` … `ACM_S05_…` (13 CSVs) | Per-search results, 9 columns: `source_page, rank, type_date, title, authors, publication, doi, url, abstract` |
| [ACM_S02_processing-notes_2026-11-30.md](ACM_S02_processing-notes_2026-11-30.md) | How S02 was finalised: how 12 pages of raw text became 560 records, including the count chain and the page-boundary duplicates |
| `screenshots/` | 13 result-page screenshots |

## Per-search details

| ID | Topic | Topic terms (excerpt) | Page hits | Saved |
|---|---|---|---:|---:|
| C01 | Autonomous driving | `"autonomous driving" OR "automated driving" OR "self-driving" OR "autonomous vehicle"` | 256 | 255 |
| C02 | UAV | `UAV OR UAVs OR drone OR drones OR "unmanned aerial vehicle"(s) …` | 130 | 126 |
| C03 | Unmanned ground systems | `UGV OR UGVs OR "unmanned ground vehicle"(s) OR "mobile robot"(s) …` | 48 | 48 |
| C04 | Autonomous underwater systems | `AUV OR AUVs OR "autonomous underwater vehicle"(s) …` | 11 | 11 |
| C05 | Embodied agents | `"embodied agent"(s) OR "embodied AI" OR "vision-language-action" OR "robotic manipulation"` | 27 | 27 |
| C06 | Unmanned systems and swarms | `"unmanned system"(s) OR "autonomous system"(s) OR "robot swarm"(s) OR "swarm robotics"` | 114 | 113 |
| S01 | Planning and prediction | `"task planning" OR "path planning" OR "trajectory planning" OR "motion planning" OR "trajectory prediction"` | 73 | 73 |
| S02 | Navigation and localisation | `navigation OR SLAM OR localization OR localisation OR "route planning"` | 574 | **560** |
| S03a | Perception (1) | `"image classification" OR "object detection" OR "object recognition" OR "semantic segmentation" OR "lane detection"` | 196 | 195 |
| S03b | Perception (2) | `"traffic sign recognition" OR "traffic-sign recognition" OR "traffic light recognition" OR "traffic-light recognition"` | 11 | 11 |
| S04 | LiDAR and fusion | `LiDAR OR "point cloud"(s) OR "sensor fusion" OR "multi-sensor fusion" OR "multisensor fusion"` | 99 | 98 |
| S05 | Control and end-to-end | `"motion control" OR "vehicle control" OR "robot control" OR "flight control" OR "end-to-end driving"` | 62 | 62 |
| E00 | Method variants | `"metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing"` | 22 | 22 |
| | **Total** | | **1623** | **1601** |

The 22-record difference (1623 − 1601) is entirely records published after 2026-10-31: C01 1, C02 4 (November 2026 records logged separately), C06 1 (a November 2026 proceedings), S03a 1, S04 1, plus 9 late records in S02.

## Two collection batches

- The first 8 searches (C01–C06, S01, S03a) gave **848 records**, collected 2026-11-26 to 11-29 from structured exports of the result pages.
- The last 5 (S02, S03b, S04, S05, E00) gave **753 records** on 2026-11-30: S02 merged from 12 pages of site text, while S03b, S04, S05 and E00 were parsed from saved result-page HTML.
- Every CSV is a **structured transcription of a result page**, not a native ACM citation export (Basic access has no bulk export), so the `rank` and `source_page` columns preserve on-page position for cross-checking against the screenshots.

## What needs explaining in S02

[ACM_S02_processing-notes_2026-11-30.md](ACM_S02_processing-notes_2026-11-30.md) records the full chain: 575 / 574 on the page (index fluctuation during collection) → 574 captured across 12 pages → minus 5 **page-boundary duplicates** (captured on two adjacent pages, e.g. TestGPT-Server at rank 399/401) → 569 unique → minus 9 past the cut-off → **560 saved**.

Two points not to misread:

1. Those 5 duplicates are pagination artefacts, not bibliographic duplicates, so they are removed even at this stage, where within-database deduplication was otherwise deferred.
2. The gap between 569 unique records and the 574 shown cannot be recovered from the saved text. The only defensible statement is "the live index fluctuated; 569 unique records were saved" — never "all 574 / 575 saved".

## Next

Within-database deduplication: [02_ACM_deduplicated.xlsx](../../02_within-database/02_ACM_deduplicated.xlsx), 1601 → 632. The 969 removals are mostly the same paper appearing in several topic groups, since the 13 groups' terms overlap. That workbook keeps the original columns and only the surviving rows, with no dedup-key column; the dedup criteria are described in [within-database guide](../../02_within-database/README.md).
