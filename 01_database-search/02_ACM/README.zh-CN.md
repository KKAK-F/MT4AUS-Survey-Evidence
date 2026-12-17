# 02 ACM Digital Library

> English version: [README.md](README.md)

ACM 这一库共 **13 组、1601 条**正式结果。检索字段为 `All`（ACM Full-Text Collection），站点年份筛选 `AfterYear=2016 & BeforeYear=2026`，检索式统一为 `("metamorphic testing" OR "metamorphic relation") AND (该组主题词)`。

## 文件清单

| 文件 | 说明 |
|---|---|
| `ACM_C01_…` … `ACM_S05_…`（13 个 CSV） | 逐组结果，9 列：`source_page, rank, type_date, title, authors, publication, doi, url, abstract` |
| `screenshots/` | 13 张结果页截图（一组一张） |

## 逐组对照

| 编号 | 主题 | 检索式主题词（节选） | 页面命中 | 正式保存 |
|---|---|---|---:|---:|
| C01 | 自动驾驶 | `"autonomous driving" OR "automated driving" OR "self-driving" OR "autonomous vehicle"` | 256 | 255 |
| C02 | 无人机 | `UAV OR UAVs OR drone OR drones OR "unmanned aerial vehicle"(s) …` | 130 | 126 |
| C03 | 无人地面系统 | `UGV OR UGVs OR "unmanned ground vehicle"(s) OR "mobile robot"(s) …` | 48 | 48 |
| C04 | 自主水下系统 | `AUV OR AUVs OR "autonomous underwater vehicle"(s) …` | 11 | 11 |
| C05 | 具身智能体 | `"embodied agent"(s) OR "embodied AI" OR "vision-language-action" OR "robotic manipulation"` | 27 | 27 |
| C06 | 无人系统与集群 | `"unmanned system"(s) OR "autonomous system"(s) OR "robot swarm"(s) OR "swarm robotics"` | 114 | 113 |
| S01 | 规划与预测 | `"task planning" OR "path planning" OR "trajectory planning" OR "motion planning" OR "trajectory prediction"` | 73 | 73 |
| S02 | 导航与定位 | `navigation OR SLAM OR localization OR localisation OR "route planning"` | 574 | **560** |
| S03a | 视觉感知(1) | `"image classification" OR "object detection" OR "object recognition" OR "semantic segmentation" OR "lane detection"` | 196 | 195 |
| S03b | 视觉感知(2) | `"traffic sign recognition" OR "traffic-sign recognition" OR "traffic light recognition" OR "traffic-light recognition"` | 11 | 11 |
| S04 | 激光雷达与融合 | `LiDAR OR "point cloud"(s) OR "sensor fusion" OR "multi-sensor fusion" OR "multisensor fusion"` | 99 | 98 |
| S05 | 控制与端到端 | `"motion control" OR "vehicle control" OR "robot control" OR "flight control" OR "end-to-end driving"` | 62 | 62 |
| E00 | 方法补漏 | `"metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing"` | 22 | 22 |
| | **合计** | | **1623** | **1601** |


## 分两批完成的痕迹

- 前 8 组（C01–C06、S01、S03a）共 **848 条**，2026-11-26—11-29 完成，输入是结果页导出的结构化文本。
- 后 5 组（S02、S03b、S04、S05、E00）共 **753 条**，2026-11-30 收尾：其中 S02 从 12 页站点原始文本合并，S03b / S04 / S05 / E00 从结果页 HTML 快照解析。
- 所有 CSV 都是**结果页的结构化整理**，不是 ACM 原生引文导出（ACM Basic 无批量导出权限），`rank` 与 `source_page` 两列保留了页面位置，便于回查截图。

## 下一步

库内去重见 [02_ACM_deduplicated.xlsx](../../02_within-database/02_ACM_deduplicated.xlsx)：1601 → 632，减掉的 969 条主要是同一篇论文在多个主题组里重复出现（13 组的主题词彼此有交集）。