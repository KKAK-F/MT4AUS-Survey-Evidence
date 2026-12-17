# 06 arXiv · 查询证据截图（screenshots）

> English version: [README.md](README.md)

14 张：13 个检索组的查询结果页，其中 C01 有 2 张（同一检索式的两次截取）。文件名的日期段即检索时使用的 `submittedDate` 范围。

| 编号 | 截图文件 | 条数 |
|---|---|---:|
| C01 | [arXiv_C01_autonomous-driving_result-count_2016-01-01_to_2026-10-31_2026-11-26.png](arXiv_C01_autonomous-driving_result-count_2016-01-01_to_2026-10-31_2026-11-26.png) | 19 |
| C01 | [arXiv_C01_autonomous-driving_result-count_2026-11-26.png](arXiv_C01_autonomous-driving_result-count_2026-11-26.png) | 19（同名早期版本） |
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

## 这些截图的价值

- **证明时间窗是精确日范围。** arXiv 的界面会把 `submittedDate:[201601010000 TO 202610312359]` 显示为「2016-01-01 至 2026-10-31」，截图能直接看到检索式与这个日期区间，这是本库可以宣称「严格时间窗」的依据（其他五库都不能）。
- **证明零命中是真的零命中。** S03b、S04、S05 三张截图页面显示 `Sorry, your query returned no results`，配合零条 XML 与只有表头的 CSV，三者互相印证。
- **C01 的两张是同式两次截取**，条数一致（19），保留双份只为留痕，不构成两套口径。

## 注意

截图为查询证据，不作为逐条数据源；逐条记录以 `../` 下的 CSV 与 Export API 的 XML 为准。
