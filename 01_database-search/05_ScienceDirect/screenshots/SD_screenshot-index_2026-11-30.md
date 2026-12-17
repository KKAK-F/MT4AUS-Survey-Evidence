# ScienceDirect 结果页截图 · 逐组索引（2026-11-30）

> 以下为采集时的记录。历史日志、脚本及已排除文件可能未随包提供。当前文件路径见[文件名对照表](../../../filename-map.csv)。

归档位置：`01_database-search/05_ScienceDirect/screenshots/`
**13 组各 1 张，无重复、无缺组**，其中 12 组有 CSV / RIS，C05 零命中，仅有截图。

## 1. 逐组对照

| 检索组 | 截图文件 | 对应结果文件 |
|---|---|---|
| C01 自动驾驶 | `ScienceDirect_C01_result-count_filtered_2026-11-26.png` | `ScienceDirect_C01_autonomous-driving_raw-results_2026-11-26.ris` + 结果表 CSV |
| C02 UAV | `ScienceDirect_C02_UAV_result-count_2026-11-26.png` | `ScienceDirect_C02_UAV_raw-results_2026-11-26.ris` + 结果表 CSV |
| C03 UGV | `ScienceDirect_C03_UGV_result-count_2026-11-26.png` | `ScienceDirect_C03_UGV_raw-results_2026-11-26.ris` + 结果表 CSV |
| C04 AUV | `ScienceDirect_C04_AUV_result-count_2026-11-26.png` | `ScienceDirect_C04_AUV_raw-results_2026-11-26.ris` + 含 0 命中空表 |
| C05 具身智能体 | `ScienceDirect_C05_embodied-agents_result-count_2026-11-26.png` | **0 命中**：无 RIS / CSV，仅保留查询证据，日志记 0/0 |
| C06 无人系统与集群 | `ScienceDirect_C06_unmanned-systems-and-swarms_result-count_2026-11-26.png` | `ScienceDirect_C06_unmanned-systems-and-swarms_raw-results_2026-11-26.ris` + 结果表 CSV |
| S01 规划与预测 | `ScienceDirect_S01_planning-and-prediction_result-count_2026-11-26.png` | `ScienceDirect_S01_规划与预测_...ris` + 结果表 CSV |
| S02 导航与定位 | `ScienceDirect_S02_navigation-and-localization_result-count_2026-11-28.png` | `ScienceDirect_S02_导航与定位_...ris` + 结果表 CSV |
| S03a 视觉感知 | `ScienceDirect_S03a_visual-perception_result-count_2026-11-28.png` | `ScienceDirect_S03a_视觉感知_...ris` + 结果表 CSV |
| S03b 交通标志识别 | `ScienceDirect_S03b_traffic-sign-and-signal-recognition_result-count_2026-11-28.png` | `ScienceDirect_S03b_交通标志识别_...ris` + 结果表 CSV |
| S04 激光雷达与融合 | `ScienceDirect_S04_lidar-and-sensor-fusion_result-count_2026-11-28.png` | `ScienceDirect_S04_激光雷达与融合_...ris` + 结果表 CSV |
| S05 控制与端到端 | `ScienceDirect_S05_control-and-end-to-end_result-count_2026-11-28.png` | `ScienceDirect_S05_控制与端到端_...ris` + 结果表 CSV |
| E00 方法补漏 | `ScienceDirect_E00_supplementary-methods_result-count_2026-11-28.png` | `ScienceDirect_E00_方法补漏_...ris` + 结果表 CSV |

> 各组的**页面命中数与保留数以 `02_统一检索日志/00_检索日志.xlsx`「检索式与范围」为准**，本索引不另抄数字，避免与日志产生第二套口径。SD 合计：原始保存 **344**（含 7 条超期）/ 日期范围内 **337**，两个数字分列、不可择一冒充。

## 2. 已移出交付包的 2 张（非证据，未永久删除）

| 原文件（位于 `05_ScienceDirect/` 根目录） | 画面内容 | 移出原因 |
|---|---|---|
| `screenshots_ScienceDirect_网络错误_2026-11-26.png` | `Your request could not be processed due to a network issue` + cookie 同意弹窗 | 站点故障页，不含任何检索结果 |
| `screenshots_ScienceDirect_C01_结果_2026-11-26.png` | 仅检索框 + 加载中圆点，结果区空白、检索式被截断 | 年份筛选前的加载中页面；项目状态文档早已注明「不可作为筛选后证据，筛后总览截图仍需补存」，而筛后截图已在 `screenshots/` 内归档 |

**日志备注澄清**：`00_检索日志.xlsx` 中 C01 行曾写 `05_ScienceDirect/screenshots_ScienceDirect_C01_结果_2026-11-26.png（未筛选前截图；筛后截图待补）`，这是 11-26 当时的历史状态记录。实际交付证据为本索引第 1 节 C01 行的 `screenshots/ScienceDirect_C01_result-count_filtered_2026-11-26.png`。日志保留历史措辞不改，以免改写已定稿的执行台账。

两张原图备份在交付包外的 `_交付包截图排除备份_2026-11-30/`，可随时移回。

## 3. 性质边界

- 均为 **ScienceDirect 结果页总览截图**，可辨认检索式、筛选条件、命中数与分页；仅作检索过程证据。
- **不作逐条结构化数据源**：逐条记录以站点原生 `.ris` 与结果表 CSV 为准。
- C05 为 0 命中组，按协议同样保留查询证据与空表，不因无结果而删除截图。
