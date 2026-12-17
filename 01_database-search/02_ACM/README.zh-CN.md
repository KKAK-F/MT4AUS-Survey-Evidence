# 02 ACM Digital Library

> English version: [README.md](README.md)

ACM 这一库共 **13 组、1601 条**正式结果。检索字段为 `All`（ACM Full-Text Collection），站点年份筛选 `AfterYear=2016 & BeforeYear=2026`，再逐条按 `Published` 精确到 2026-10-31。检索式统一为 `("metamorphic testing" OR "metamorphic relation") AND (该组主题词)`。

## 文件清单

| 文件 | 说明 |
|---|---|
| `ACM_C01_…` … `ACM_S05_…`（13 个 CSV） | 逐组结果，9 列：`source_page, rank, type_date, title, authors, publication, doi, url, abstract` |
| [ACM_S02_processing-notes_2026-11-30.md](ACM_S02_processing-notes_2026-11-30.md) | S02 的收尾处理说明：12 页原始文本如何合并成 560 条，含计数链与页边界重复明细 |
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

1623 − 1601 = 22 条差异，全部是「晚于 2026-10-31」的排除：C01 1 条、C02 4 条（2026 年 11 月记录单独归档）、C06 1 条（2026 年 11 月会议录）、S03a 1 条、S04 1 条，加上 S02 的 9 条超期。

## 分两批完成的痕迹

- 前 8 组（C01–C06、S01、S03a）共 **848 条**，2026-11-26—11-29 完成，输入是结果页导出的结构化文本。
- 后 5 组（S02、S03b、S04、S05、E00）共 **753 条**，2026-11-30 收尾：其中 S02 从 12 页站点原始文本合并，S03b / S04 / S05 / E00 从结果页 HTML 快照解析。
- 所有 CSV 都是**结果页的结构化整理**，不是 ACM 原生引文导出（ACM Basic 无批量导出权限），`rank` 与 `source_page` 两列保留了页面位置，便于回查截图。

## S02 要特别说明的地方

[ACM_S02_processing-notes_2026-11-30.md](ACM_S02_processing-notes_2026-11-30.md) 记录了完整计数链：页面显示 575 / 574（采集期间索引波动）→ 12 页抓取 574 → 扣 5 条**页边界重复**（相邻页各抓一次，如 rank 399/401 的 TestGPT-Server）→ 569 条唯一 → 扣 9 条晚于截止日 → **560 条正式保存**。

两点不要误读：

1. 那 5 条重复是分页位移造成的**抓取技术性重复**，不是文献学意义上的重复，因此本阶段（约定「暂不做库内去重」）也要先扣掉。
2. 569 与 574 之间的差额客观存在、无法从已保存页面文本补回，交付表述只能是「站点实时索引波动，保存 569 条唯一记录」，不能说「574 / 575 条全部保存」。

## 下一步

库内去重见 [02_ACM_deduplicated.xlsx](../../02_within-database/02_ACM_deduplicated.xlsx)：1601 → 632，减掉的 969 条主要是同一篇论文在多个主题组里重复出现（13 组的主题词彼此有交集）。该工作簿保留原始列、只保留判重后的唯一行，未附判重键列，判重口径说明见 [库内去重说明](../../02_within-database/README.zh-CN.md)。
