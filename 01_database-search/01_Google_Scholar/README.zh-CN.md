# 01 Google Scholar（PoP）

> English version: [README.md](README.md)

Google Scholar 这一库用 **Harzing's Publish or Perish 8.20.5889.9811（Windows GUI）** 检索并导出，13 组共 **2559 条**，是本包里条数最多的来源。检索式口径为**裸词式**（`metamorphic` 用裸词、以 OR 串接主题词），年份框 `Years 0 – 2026`，`Maximum results 200`。

## 文件清单

| 文件 / 目录 | 说明 |
|---|---|
| [C01_autonomous-driving.csv](C01_autonomous-driving.csv) … [E00_supplementary-methods.csv](E00_supplementary-methods.csv)（13 个） | 各组 PoP 原生导出，26 列：`Cites, Authors, Title, Year, Source, Publisher, ArticleURL, CitesURL, GSRank, QueryDate, Type, DOI, ISSN, CitationURL, Volume, Issue, StartPage, EndPage, ECC, CitesPerYear, CitesPerAuthor, AuthorCount, Age, Abstract, FullTextURL, RelatedURL` |
| `pop_export/` | 13 个 `.pxa` 会话文件（PoP 原生检索存档，可在 PoP 内重新打开）与打包的 [pop_export.zip](pop_export.zip) |
| `screenshots/` | 13 张 PoP 界面截图 + 截图索引与检索词提取说明 |

## 逐组对照

| 编号 | 主题 | Keywords 主题词（节选） | 条数 | 其中仅标 2026 |
|---|---|---|---:|---:|
| C01 | 自动驾驶 | `"autonomous driving" OR "automated driving" OR "self-driving" OR "autonomous vehicle"(s) OR "driverless vehicle"(s)` | 200 | 30 |
| C02 | 无人机 | `UAV OR UAVs OR drone OR drones OR "unmanned aerial vehicle"(s) OR "uncrewed aerial vehicle"(s)` | 200 | 30 |
| C03 | 无人地面系统 | `UGV OR UGVs OR "unmanned ground vehicle"(s) OR "mobile robot"(s) OR "autonomous robot"(s) OR "delivery robot"(s)` | 200 | 15 |
| C04 | 自主水下系统 | `AUV OR AUVs OR "autonomous underwater vehicle"(s) OR "unmanned underwater vehicle"(s)` | 200 | 9 |
| C05 | 具身智能体 | `"embodied agent"(s) OR "embodied AI" OR "embodied intelligence" OR "vision-language-action" OR "robotic manipulation"` | 200 | 61 |
| C06 | 无人系统与集群 | `"unmanned system"(s) OR "autonomous system"(s) OR "robot swarm"(s) OR "swarm robotics"` | 200 | 32 |
| S01 | 规划与预测 | `"task planning" OR "path planning" OR "trajectory planning" OR "motion planning" OR "trajectory prediction"` | 200 | 16 |
| S02 | 导航与定位 | `navigation OR SLAM OR localization OR localisation OR "route planning"` | 200 | 1 |
| S03a | 视觉感知(1) | `"image classification" OR "object detection" OR "object recognition" OR "semantic segmentation" OR "lane detection"` | 200 | 24 |
| S03b | 视觉感知(2) | `"traffic sign recognition" OR "traffic-sign recognition" OR "traffic light recognition" OR "traffic-light recognition"` | **159** | 28 |
| S04 | 激光雷达与融合 | `LiDAR OR "point cloud"(s) OR "sensor fusion" OR "multi-sensor fusion" OR "multisensor fusion"` | 200 | 19 |
| S05 | 控制与端到端 | `"motion control" OR "vehicle control" OR "robot control" OR "flight control" OR "end-to-end driving"` | 200 | 15 |
| E00 | 方法补漏 | `"metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing"`（本组不带前导 `metamorphic`） | 200 | 23 |
| | **合计** | | **2559** | **303** |

12 × 200 + 159 = 2559。E00 是唯一不带 `metamorphic` 前缀的组，用来补「方法名变体」的漏检。

## 这一库怎么读

1. **2559 是「实际保存条数（未去重）」。** 每一组的保存量设置为200 条上限（S03b 自然命中 159）。
2. **时间窗口是 Years 0–2026**，没有设起始年。因此 2559 条里包含 658 条早于 2016、79 条年份为空。
3. **裸词 `metamorphic` + 全字段检索会带进同形异义噪声**（地质学「变质（岩）」、可重构硬件等）。这些是检索式的真实命中，不是数据录入错误；判定不相关属下一阶段（题目初筛）职责，本目录一律保留原样。

## 下一步

`../02_ACM` … `../06_arXiv` 为其余五库；去重从 [01_Google_Scholar_deduplicated.xlsx](../../02_within-database/01_Google_Scholar_deduplicated.xlsx) 开始（2559 → 1934）。
