# 02 ACM Digital Library

> [简体中文](README.zh-CN.md)

The ACM search yielded **1,601 saved records across 13 groups**. We searched `All` in the ACM Full-Text Collection with the year filter `AfterYear=2016 & BeforeYear=2026`. Each query followed the pattern `("metamorphic testing" OR "metamorphic relation") AND (topic terms for the group)`.

## Files

| Files | Description |
|---|---|
| `ACM_C01_…` … `ACM_S05_…` (13 CSV files) | Results by group with nine columns (`source_page, rank, type_date, title, authors, publication, doi, url, abstract`) |
| `screenshots/` | 13 results page screenshots, one per group |

## Results by query group

| ID | Topic | Topic terms (excerpt) | Hits shown | Records saved |
|---|---|---|---:|---:|
| C01 | Autonomous driving | `"autonomous driving" OR "automated driving" OR "self-driving" OR "autonomous vehicle"` | 256 | 255 |
| C02 | Unmanned aerial vehicles | `UAV OR UAVs OR drone OR drones OR "unmanned aerial vehicle"(s) …` | 130 | 126 |
| C03 | Unmanned ground systems | `UGV OR UGVs OR "unmanned ground vehicle"(s) OR "mobile robot"(s) …` | 48 | 48 |
| C04 | Autonomous underwater systems | `AUV OR AUVs OR "autonomous underwater vehicle"(s) …` | 11 | 11 |
| C05 | Embodied agents | `"embodied agent"(s) OR "embodied AI" OR "vision-language-action" OR "robotic manipulation"` | 27 | 27 |
| C06 | Unmanned systems and swarms | `"unmanned system"(s) OR "autonomous system"(s) OR "robot swarm"(s) OR "swarm robotics"` | 114 | 113 |
| S01 | Planning and prediction | `"task planning" OR "path planning" OR "trajectory planning" OR "motion planning" OR "trajectory prediction"` | 73 | 73 |
| S02 | Navigation and localization | `navigation OR SLAM OR localization OR localisation OR "route planning"` | 574 | **560** |
| S03a | Visual perception (1) | `"image classification" OR "object detection" OR "object recognition" OR "semantic segmentation" OR "lane detection"` | 196 | 195 |
| S03b | Visual perception (2) | `"traffic sign recognition" OR "traffic-sign recognition" OR "traffic light recognition" OR "traffic-light recognition"` | 11 | 11 |
| S04 | LiDAR and sensor fusion | `LiDAR OR "point cloud"(s) OR "sensor fusion" OR "multi-sensor fusion" OR "multisensor fusion"` | 99 | 98 |
| S05 | Control and end-to-end systems | `"motion control" OR "vehicle control" OR "robot control" OR "flight control" OR "end-to-end driving"` | 62 | 62 |
| E00 | Supplementary methods | `"metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing"` | 22 | 22 |
| | **Total** | | **1623** | **1601** |

## Collection in two batches

- The first eight groups (C01–C06, S01 and S03a) yielded **848 records** from 26 to 29 November 2026. The input was structured text exported from the results pages.
- The last five groups (S02, S03b, S04, S05 and E00) yielded **753 records**. Collection finished on 30 November 2026. S02 combined raw text from 12 pages. The other four groups came from HTML snapshots of their results pages.
- All CSV files contain **structured records compiled from results pages**. ACM Basic did not allow bulk citation exports. The `rank` and `source_page` columns preserve each result’s position for comparison with the screenshots.

## Next step

See [02_ACM_deduplicated.xlsx](../../02_within-database/02_ACM_deduplicated.xlsx) for within-database deduplication (1,601 → 632). Most of the 969 records removed were papers that appeared in multiple groups because the topic terms overlap across the 13 groups.
