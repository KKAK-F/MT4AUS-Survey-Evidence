# 05 ScienceDirect

> [简体中文](README.zh-CN.md)

ScienceDirect yielded **344 records across 12 groups with results**. C05 returned zero hits and has no result files. We used `Quick Search` and simplified the Boolean queries to fit the site’s limits.

- C01–C06 use `("metamorphic testing" OR "metamorphic relation" OR "metamorphic relations" OR metamorphic) AND (topic terms for the group)`
- S01–S05 and S03b use `metamorphic AND ("autonomous vehicle" OR "unmanned system" OR "mobile robot") AND (topic terms for the group)`
- E00 uses `("metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing")`

## Files

| Files | Description |
|---|---|
| 12 `…_results_….csv` / `…_page-export-with-date-checks_….csv` files | The 11 compiled fields correspond to columns F–P in [05_ScienceDirect_raw-records.xlsx](../05_ScienceDirect_raw-records.xlsx) (`No., Title, Authors, Publication Year, Publication Date (RIS Raw Field), DOI, Original URL, Publication / Source, Document Type, Inclusion Scope (through 2026-10-31), Notes`) |
| 12 `.ris` files | Native RIS citation exports match the CSV files record by record. The number of `TY  -` entries equals the CSV row count. |
| `screenshots/` | 13 results page screenshots and one screenshot index |

## Results by query group

| ID | Topic | Records | RIS | Notes |
|---|---|---:|---|---|
| C01 | Autonomous driving | 72 | 72 | — |
| C02 | Unmanned aerial vehicles (UAVs) | 26 | 26 | — |
| C03 | Unmanned ground systems (UGV) | 7 | 7 | — |
| C04 | Autonomous underwater systems (AUV) | 1 | 1 | — |
| C05 | Embodied agents | **0** | — | No hits or result files |
| C06 | Unmanned systems and swarms | 25 | 25 | — |
| S01 | Planning and prediction | 35 | 35 | — |
| S02 | Navigation and localization | 76 | 76 | — |
| S03a | Visual perception (1) | 38 | 38 | — |
| S03b | Visual perception (2) | 1 | 1 | — |
| S04 | LiDAR and sensor fusion | 30 | 30 | — |
| S05 | Control and end-to-end systems | 27 | 27 | — |
| E00 | Supplementary methods | 6 | 6 | — |
| | **Total** | **344** | **344** | |

## Why C05 has no result files

C05 (embodied agents) returned no hits on ScienceDirect, so the folder contains only a screenshot for this group. The absence of CSV and RIS files is intentional. The search log leaves the hit count blank and records “0 hits, no CSV.” A second check confirmed the result.

## Next step

See [05_ScienceDirect_deduplicated.xlsx](../../02_within-database/05_ScienceDirect_deduplicated.xlsx) for within-database deduplication (344 → 154).
