# 06 arXiv — query-evidence screenshots (screenshots)

> 中文版：[README.zh-CN.md](README.zh-CN.md)

14 files: the query result page for 13 searches, with C01 captured twice. The date range in each filename is the `submittedDate` window used for that query.

| ID | Screenshot | Records |
|---|---|---:|
| C01 | [arXiv_C01_autonomous-driving_result-count_2016-01-01_to_2026-10-31_2026-11-26.png](arXiv_C01_autonomous-driving_result-count_2016-01-01_to_2026-10-31_2026-11-26.png) | 19 |
| C01 | [arXiv_C01_autonomous-driving_result-count_2026-11-26.png](arXiv_C01_autonomous-driving_result-count_2026-11-26.png) | 19 (earlier capture of the same query) |
| C02 | [arXiv_C02_UAV_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_C02_UAV_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | 7 |
| C03 | [arXiv_C03_unmanned-ground-systems_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_C03_unmanned-ground-systems_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | 2 |
| C04 | [arXiv_C04_autonomous-underwater-systems_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_C04_autonomous-underwater-systems_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | 1 |
| C05 | [arXiv_C05_embodied-agents_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_C05_embodied-agents_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | 2 |
| C06 | [arXiv_C06_unmanned-systems-and-swarms_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_C06_unmanned-systems-and-swarms_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | 7 |
| S01 | [arXiv_S01_planning-and-prediction_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_S01_planning-and-prediction_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | 2 |
| S02 | [arXiv_S02_navigation-and-localization_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_S02_navigation-and-localization_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | 1 |
| S03a | [arXiv_S03a_visual-perception_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_S03a_visual-perception_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | 1 |
| S03b | [arXiv_S03b_traffic-sign-recognition_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_S03b_traffic-sign-recognition_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | **0** |
| S04 | [arXiv_S04_lidar-and-sensor-fusion_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_S04_lidar-and-sensor-fusion_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | **0** |
| S05 | [arXiv_S05_control-and-end-to-end_result-count_2016-01-01_to_2026-10-31_2026-11-28.png](arXiv_S05_control-and-end-to-end_result-count_2016-01-01_to_2026-10-31_2026-11-28.png) | **0** |

## Why these matter

- **They prove the window is day-exact.** The arXiv UI renders `submittedDate:[201601010000 TO 202610312359]` as "2016-01-01 to 2026-10-31", visible together with the query string. This is the basis for claiming an exact time window for this database — something the other five cannot support.
- **They prove the zero-hit searches really are zero.** The S03b, S04 and S05 pages show `Sorry, your query returned no results`, which corroborates the header-only CSVs and the empty XML responses three ways.
- **The two C01 files are the same query captured twice**, both with 19 records; they are kept for provenance only and do not create a second set of figures.

## Note

Screenshots are query evidence, not a record-level source; record data comes from the CSVs in `../` and from the Export-API XML.
