# 02 ACM · 结果页截图（screenshots）

> English version: [README.md](README.md)

13 张截图，一组一张，覆盖 ACM 全部 13 个检索组。编号与 `../` 下的 CSV 一一对应。

| 编号 | 截图文件 | 页面命中 | 正式保存 |
|---|---|---:|---:|
| C01 | [ACM_C01_page-02_user-screenshot_2026-11-26.png](ACM_C01_page-02_user-screenshot_2026-11-26.png) | 256 | 255 |
| C02 | [ACM_C02_user-screenshot_2026-11-29.png](ACM_C02_user-screenshot_2026-11-29.png) | 130 | 126 |
| C03 | [ACM_C03_result-count_2026-11-30.jpg](ACM_C03_result-count_2026-11-30.jpg) | 48 | 48 |
| C04 | [ACM_C04_result-count_2026-11-30.jpg](ACM_C04_result-count_2026-11-30.jpg) | 11 | 11 |
| C05 | [ACM_C05_result-count_2026-11-30.jpg](ACM_C05_result-count_2026-11-30.jpg) | 27 | 27 |
| C06 | [ACM_C06_result-count_2026-11-30.jpg](ACM_C06_result-count_2026-11-30.jpg) | 114 | 113 |
| S01 | [ACM_S01_result-count_2026-11-30.jpg](ACM_S01_result-count_2026-11-30.jpg) | 73 | 73 |
| S02 | [ACM_S02_result-count_2026-11-30.jpg](ACM_S02_result-count_2026-11-30.jpg) | 574 | 560 |
| S03a | [ACM_S03a_result-count_2026-11-30.jpg](ACM_S03a_result-count_2026-11-30.jpg) | 196 | 195 |
| S03b | [ACM_S03b_result-count_2026-11-30.jpg](ACM_S03b_result-count_2026-11-30.jpg) | 11 | 11 |
| S04 | [ACM_S04_result-count_2026-11-30.jpg](ACM_S04_result-count_2026-11-30.jpg) | 99 | 98 |
| S05 | [ACM_S05_result-count_2026-11-30.jpg](ACM_S05_result-count_2026-11-30.jpg) | 62 | 62 |
| E00 | [ACM_E00_result-count_2026-11-30.jpg](ACM_E00_result-count_2026-11-30.jpg) | 22 | 22 |

## 命名与用途

命名格式为 `ACM_<检索编号>_<主题>_<证据类型>_<日期>`，`总结果` 指该检索式的结果页顶部（含 Results 计数），`第02页` / `用户截图` 指额外补充的页面快照。

用途有三个：

1. 佐证「页面命中数」——日志里 ACM 的命中总数 1623 就是这 13 个数字之和。
2. 解释「命中 vs 保存」的差：C01、C02、C06、S03a、S04 的差全是晚于 2026-10-31 的记录；S02 另有 5 条页边界重复与 9 条超期，详见 [ACM_S02_processing-notes_2026-11-30.md](../ACM_S02_processing-notes_2026-11-30.md)。
3. 为「CSV 是结构化整理而非原生导出」这一事实留下视觉对照：`rank` / `source_page` 两列可直接与截图上的排名对照。

## 注意

- 截图上的 Results 数是**采集当时的实时值**。S02 的页面在 575 ↔ 574 之间波动过，本目录保存的是抓取时的那一版，最终计数按 574 记。
- 截图不改变任何 CSV 或日志数字，只作证据。
