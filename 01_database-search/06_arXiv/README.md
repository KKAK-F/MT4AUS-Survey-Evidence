# 06 arXiv

> 中文版：[README.zh-CN.md](README.zh-CN.md)

arXiv contributes **13 searches, 44 records** — the fewest of the six, but **the only database with a day-exact time window**: every query used `submittedDate:[201601010000 TO 202610312359]` rather than a year filter.

## Files

| File | Description |
|---|---|
| 13 CSVs | 6 columns: `arXiv ID, Title, Authors, Submission and announcement date, DOI, Original URL` |
| 12 XML | Raw Atom responses from the arXiv Export API (`<entry>` count = record count); C01 has no XML |
| `screenshots/` | 14 query-evidence screenshots |

## Per-search details

| ID | Topic | Records | Method | Query (excerpt) |
|---|---|---:|---|---|
| C01 | Autonomous driving | 19 | site search UI | `metamorphic testing autonomous driving` (spaces act as AND) |
| C02 | UAV | 7 | Export API | `(all:metamorphic) AND (all:UAV OR all:drone OR all:"unmanned aerial vehicle") AND submittedDate:[…]` |
| C03 | Unmanned ground systems | 2 | Export API | `(all:metamorphic) AND (all:UGV OR all:"unmanned ground vehicle" OR all:"mobile robot") AND submittedDate:[…]` |
| C04 | Autonomous underwater systems | 1 | Export API | `(all:metamorphic) AND (all:AUV OR all:"autonomous underwater vehicle" …) AND submittedDate:[…]` |
| C05 | Embodied agents | 2 | Export API | `(all:metamorphic) AND (all:"embodied agent" OR all:"embodied AI" …) AND submittedDate:[…]` |
| C06 | Unmanned systems and swarms | 7 | Export API | `(all:metamorphic) AND (all:"unmanned system" OR all:"autonomous system" OR all:"robot swarm" …)` |
| S01 | Planning and prediction | 2 | Export API | `metamorphic` + `"task planning"` / `"path planning"` / `"trajectory planning"` … |
| S02 | Navigation and localisation | 1 | Export API | `metamorphic` + `navigation` / `SLAM` / `localization` … |
| S03a | Perception (1) | 1 | Export API | `metamorphic` + `"object detection"` / `"semantic segmentation"` … |
| S03b | Perception (2) | **0** | Export API | `"traffic sign recognition"` family, **0 hits** |
| S04 | LiDAR and fusion | **0** | Export API | `LiDAR` / `"point cloud"` / `"sensor fusion"` family, **0 hits** |
| S05 | Control and end-to-end | **0** | Export API | `"motion control"` / `"flight control"` / `"end-to-end driving"` family, **0 hits** |
| E00 | Method variants | 2 | Export API | `"metamorphic exploration"` / `"metamorphic fuzzing"` … |
| | **Total** | **44** | | |

## How to read this database

1. **44 is the complete set of hits within the window** — no cap, nothing removed. arXiv has no 200-record ceiling and there are no late records, so this figure can be used directly as "submittedDate hits within 2016-01-01 – 2026-10-31".
2. **Three zero-hit searches keep empty result files**: header-only CSVs and XML with 0 `<entry>` elements. The empty files are deliberate evidence that the query ran and returned nothing.
3. **C01 used the site UI rather than the API**, so it has a CSV but no XML; the other 12 keep the raw Export-API XML so `published` and `updated` dates can be re-checked per record.
4. **Preprints and published versions count as separate records.** arXiv records often duplicate the ACM / Springer version; those duplicates are handled at cross-database deduplication and screening (the `有正式版本，这是arkiv` reason in the screening sheet is one such case). Nothing is merged in advance here.

## Next

Within-database deduplication: [06_arXiv_deduplicated.xlsx](../../02_within-database/06_arXiv_deduplicated.xlsx) (44 → 31).
