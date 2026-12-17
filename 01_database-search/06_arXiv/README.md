# 06 arXiv

> [简体中文](README.zh-CN.md)

The arXiv search yielded **44 records across 13 groups**.

## Files

| Files | Description |
|---|---|
| 13 CSV files | Six columns (`arXiv ID, Title, Authors, Submission and announcement date, DOI, Original URL`) |
| 12 XML files | Raw Atom responses from the arXiv Export API. The number of `<entry>` elements equals the record count for each group. C01 has no XML file. |
| `screenshots/` | 14 screenshots documenting the searches |

## Results by query group

| ID | Topic | Records | Collection method | Query (excerpt) |
|---|---|---:|---|---|
| C01 | Autonomous driving | 19 | Website search interface | `metamorphic testing autonomous driving` (spaces act as AND) |
| C02 | Unmanned aerial vehicles | 7 | Export API | `(all:metamorphic) AND (all:UAV OR all:drone OR all:"unmanned aerial vehicle") AND submittedDate:[…]` |
| C03 | Unmanned ground systems | 2 | Export API | `(all:metamorphic) AND (all:UGV OR all:"unmanned ground vehicle" OR all:"mobile robot") AND submittedDate:[…]` |
| C04 | Autonomous underwater systems | 1 | Export API | `(all:metamorphic) AND (all:AUV OR all:"autonomous underwater vehicle" …) AND submittedDate:[…]` |
| C05 | Embodied agents | 2 | Export API | `(all:metamorphic) AND (all:"embodied agent" OR all:"embodied AI" …) AND submittedDate:[…]` |
| C06 | Unmanned systems and swarms | 7 | Export API | `(all:metamorphic) AND (all:"unmanned system" OR all:"autonomous system" OR all:"robot swarm" …)` |
| S01 | Planning and prediction | 2 | Export API | `metamorphic` + `"task planning"`/`"path planning"`/`"trajectory planning"` … |
| S02 | Navigation and localization | 1 | Export API | `metamorphic` + `navigation`/`SLAM`/`localization` … |
| S03a | Visual perception (1) | 1 | Export API | `metamorphic` + `"object detection"`/`"semantic segmentation"` … |
| S03b | Visual perception (2) | **0** | Export API | `"traffic sign recognition"` and related terms, **0 hits** |
| S04 | LiDAR and sensor fusion | **0** | Export API | `LiDAR`/`"point cloud"`/`"sensor fusion"` and related terms, **0 hits** |
| S05 | Control and end-to-end systems | **0** | Export API | `"motion control"`/`"flight control"`/`"end-to-end driving"` and related terms, **0 hits** |
| E00 | Supplementary methods | 2 | Export API | `"metamorphic exploration"`/`"metamorphic fuzzing"` … |
| | **Total** | **44** | | |

## Notes

1. **The three groups with zero hits (S03b, S04 and S05) retain their empty result files.** Each CSV contains only the header, and each XML file contains zero `<entry>` elements.
2. **C01 used the website search interface**, so it has a CSV file only. The other 12 groups retain the original XML responses from the Export API, which can be used to verify each record’s `published` and `updated` dates.
3. **Preprints and published versions count as separate records.** An arXiv record often duplicates a version published by ACM or Springer. These records remain separate here for cross-database deduplication and initial screening. One example is `arXiv preprint (published version available)` in the `Exclusion Reason` column of [full_text_and_note.xlsx](../../06_full-text/full_text_and_note.xlsx).

## Next step

See [06_arXiv_deduplicated.xlsx](../../02_within-database/06_arXiv_deduplicated.xlsx) for within-database deduplication (44 → 31).
