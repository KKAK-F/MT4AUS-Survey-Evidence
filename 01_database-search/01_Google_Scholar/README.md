# 01 Google Scholar (PoP)

> [简体中文](README.zh-CN.md)

We searched Google Scholar and exported results using **Harzing's Publish or Perish 8.20.5889.9811 (Windows GUI)**. The 13 groups yielded **2,559 records**, the largest contribution from any database in the package. The queries used **unquoted `metamorphic`** with topic terms joined by OR. The settings were `Years 0 – 2026` and `Maximum results 200`.

## Files

| Files | Description |
|---|---|
| [C01_autonomous-driving.csv](C01_autonomous-driving.csv) … [E00_supplementary-methods.csv](E00_supplementary-methods.csv) (13 files) | Native PoP exports with 26 columns (`Cites, Authors, Title, Year, Source, Publisher, ArticleURL, CitesURL, GSRank, QueryDate, Type, DOI, ISSN, CitationURL, Volume, Issue, StartPage, EndPage, ECC, CitesPerYear, CitesPerAuthor, AuthorCount, Age, Abstract, FullTextURL, RelatedURL`) |
| `pop_export/` | 13 native `.pxa` search sessions that can be reopened in PoP, plus the `pop_export.zip` archive |
| `screenshots/` | 13 screenshots of the PoP interface, a screenshot index and notes on extracting query terms |

## Results by query group

| ID | Topic | Topic terms in Keywords (excerpt) | Records | Dated 2026 only |
|---|---|---|---:|---:|
| C01 | Autonomous driving | `"autonomous driving" OR "automated driving" OR "self-driving" OR "autonomous vehicle"(s) OR "driverless vehicle"(s)` | 200 | 30 |
| C02 | Unmanned aerial vehicles | `UAV OR UAVs OR drone OR drones OR "unmanned aerial vehicle"(s) OR "uncrewed aerial vehicle"(s)` | 200 | 30 |
| C03 | Unmanned ground systems | `UGV OR UGVs OR "unmanned ground vehicle"(s) OR "mobile robot"(s) OR "autonomous robot"(s) OR "delivery robot"(s)` | 200 | 15 |
| C04 | Autonomous underwater systems | `AUV OR AUVs OR "autonomous underwater vehicle"(s) OR "unmanned underwater vehicle"(s)` | 200 | 9 |
| C05 | Embodied agents | `"embodied agent"(s) OR "embodied AI" OR "embodied intelligence" OR "vision-language-action" OR "robotic manipulation"` | 200 | 61 |
| C06 | Unmanned systems and swarms | `"unmanned system"(s) OR "autonomous system"(s) OR "robot swarm"(s) OR "swarm robotics"` | 200 | 32 |
| S01 | Planning and prediction | `"task planning" OR "path planning" OR "trajectory planning" OR "motion planning" OR "trajectory prediction"` | 200 | 16 |
| S02 | Navigation and localization | `navigation OR SLAM OR localization OR localisation OR "route planning"` | 200 | 1 |
| S03a | Visual perception (1) | `"image classification" OR "object detection" OR "object recognition" OR "semantic segmentation" OR "lane detection"` | 200 | 24 |
| S03b | Visual perception (2) | `"traffic sign recognition" OR "traffic-sign recognition" OR "traffic light recognition" OR "traffic-light recognition"` | **159** | 28 |
| S04 | LiDAR and sensor fusion | `LiDAR OR "point cloud"(s) OR "sensor fusion" OR "multi-sensor fusion" OR "multisensor fusion"` | 200 | 19 |
| S05 | Control and end-to-end systems | `"motion control" OR "vehicle control" OR "robot control" OR "flight control" OR "end-to-end driving"` | 200 | 15 |
| E00 | Supplementary methods | `"metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing"` (no leading `metamorphic`) | 200 | 23 |
| | **Total** | | **2559** | **303** |

12 × 200 + 159 = 2,559. E00 is the only group without a leading `metamorphic`. It captures variants of method names that the other queries might miss.

## Interpreting the results

1. **The 2,559 records are the results saved before deduplication.** Each group had a limit of 200 saved records. S03b returned 159 hits.
2. **The year range was 0–2026**, with no lower bound. The 2,559 records include 658 from before 2016 and 79 with no year.
3. **Searching all fields for the unquoted word `metamorphic` also retrieves unrelated uses of the term**, including metamorphic rocks in geology and reconfigurable hardware. These records genuinely matched the queries. This folder preserves them as retrieved because relevance is assessed during title screening.

## Next step

The folders `../02_ACM` through `../06_arXiv` cover the other five databases. Deduplication starts with [01_Google_Scholar_deduplicated.xlsx](../../02_within-database/01_Google_Scholar_deduplicated.xlsx) (2,559 → 1,934).
