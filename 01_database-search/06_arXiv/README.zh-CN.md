# 06 arXiv

> English version: [README.md](README.md)

arXiv 这一库共 **13 组、44 条**，条数最少，但**时间窗是全包唯一精确到日的**：全部用 `submittedDate:[201601010000 TO 202610312359]` 限定，不是年份筛选。

## 文件清单

| 文件 | 说明 |
|---|---|
| 13 个 CSV | 6 列：`arXiv ID, Title, Authors, Submission and announcement date, DOI, Original URL` |
| 12 个 XML | arXiv Export API 的原始 Atom 响应（`<entry>` 数 = 该组条数），C01 无 XML |
| `screenshots/` | 14 张查询证据截图 |

## 逐组对照

| 编号 | 主题 | 条数 | 取数方式 | 检索式（节选） |
|---|---|---:|---|---|
| C01 | 自动驾驶 | 19 | 站点检索界面 | `metamorphic testing autonomous driving`（空格即 AND） |
| C02 | 无人机 | 7 | Export API | `(all:metamorphic) AND (all:UAV OR all:drone OR all:"unmanned aerial vehicle") AND submittedDate:[…]` |
| C03 | 无人地面系统 | 2 | Export API | `(all:metamorphic) AND (all:UGV OR all:"unmanned ground vehicle" OR all:"mobile robot") AND submittedDate:[…]` |
| C04 | 自主水下系统 | 1 | Export API | `(all:metamorphic) AND (all:AUV OR all:"autonomous underwater vehicle" …) AND submittedDate:[…]` |
| C05 | 具身智能体 | 2 | Export API | `(all:metamorphic) AND (all:"embodied agent" OR all:"embodied AI" …) AND submittedDate:[…]` |
| C06 | 无人系统与集群 | 7 | Export API | `(all:metamorphic) AND (all:"unmanned system" OR all:"autonomous system" OR all:"robot swarm" …)` |
| S01 | 规划与预测 | 2 | Export API | `metamorphic` + `"task planning"`/`"path planning"`/`"trajectory planning"` … |
| S02 | 导航与定位 | 1 | Export API | `metamorphic` + `navigation`/`SLAM`/`localization` … |
| S03a | 视觉感知(1) | 1 | Export API | `metamorphic` + `"object detection"`/`"semantic segmentation"` … |
| S03b | 视觉感知(2) | **0** | Export API | `"traffic sign recognition"` 系列，**0 命中** |
| S04 | 激光雷达与融合 | **0** | Export API | `LiDAR`/`"point cloud"`/`"sensor fusion"` 系列，**0 命中** |
| S05 | 控制与端到端 | **0** | Export API | `"motion control"`/`"flight control"`/`"end-to-end driving"` 系列，**0 命中** |
| E00 | 方法补漏 | 2 | Export API | `"metamorphic exploration"`/`"metamorphic fuzzing"` … |
| | **合计** | **44** | | |

## 这一库怎么读

1. **44 条 = 日期范围内全部命中，无上限、无剔除。** arXiv 没有 200 条上限，也没有超期记录，所以这里的数字可以直接当「2016-01-01—2026-10-31 的 submittedDate 命中数」使用。
2. **三组零命中（S03b、S04、S05）保留了空结果文件**：CSV 只有表头、XML 的 `<entry>` 数为 0。空文件是有意的证据，说明「检索过、确实没有」，不是漏抓。
3. **C01 走的是站点界面而非 API**，所以只有 CSV、没有 XML；其余 12 组都保留了 Export API 的原始 XML 响应，可以据此复核每条记录的 `published` 与 `updated` 日期。
4. **预印本与正式版各算一条。** arXiv 记录常与 ACM / Springer 的正式版重复，这些重复留到库间去重与初筛阶段处理（初筛里 `有正式版本，这是arkiv` 就是这类情形的标注之一），本目录不预先合并。

## 下一步

库内去重见 [06_arXiv_deduplicated.xlsx](../../02_within-database/06_arXiv_deduplicated.xlsx)（44 → 31）。
