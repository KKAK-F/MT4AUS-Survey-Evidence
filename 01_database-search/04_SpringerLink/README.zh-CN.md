# 04 SpringerLink

> English version: [README.md](README.md)

SpringerLink 这一库共 **13 组、333 条**。检索走全站检索框，检索式为 `("metamorphic testing" OR "metamorphic relation") AND ("autonomous vehicle" OR "autonomous driving" OR …一致的前缀块… ) AND (该组主题词)`，年份筛选 2016—2026。

## 文件清单

| 文件 | 说明 |
|---|---|
| 13 个 CSV | 11 列中文整理表：[04_SpringerLink_raw-records.xlsx](../04_SpringerLink_raw-records.xlsx) 中对应的 F–P 列为 `Database, Query ID, Result No., Title, Authors, Publication Date / Year, DOI, Original URL, Result Page, Abstract Snippet, Original Page File` |
| 17 个 `xx_raw-page_NN.html` | 结果页 HTML 快照，覆盖 C01（5 页）、C02（2 页）、C03、C04、C05、S01、S02（4 页）、S04（2 页） |
| `screenshots/` | 13 张结果页截图（一组一张） |

## 逐组对照

| 编号 | 主题 | 条数 | 取数方式 | 原始页快照 |
|---|---|---:|---|---:|
| C01 | 自动驾驶 | 88 | 检索结果整理 | 5 页 |
| C02 | 无人机 | 24 | 检索结果整理 | 2 页 |
| C03 | 无人地面系统 | 9 | 检索结果整理 | 1 页 |
| C04 | 自主水下系统 | 2 | 检索结果整理 | 1 页 |
| C05 | 具身智能体 | 2 | 检索结果整理 | 1 页 |
| C06 | 无人系统与集群 | 23 | **原生导出** | — |
| S01 | 规划与预测 | 15 | 检索结果整理 | 1 页 |
| S02 | 导航与定位 | 68 | **原生导出** | 4 页 |
| S03a | 视觉感知(1) | 46 | **原生导出** | — |
| S03b | 视觉感知(2) | 6 | **原生导出** | — |
| S04 | 激光雷达与融合 | 23 | 检索结果整理 | 2 页 |
| S05 | 控制与端到端 | 17 | **原生导出** | — |
| E00 | 方法补漏 | 10 | **原生导出** | — |
| | **合计** | **333** | 6 组原生导出（170 条）+ 7 组整理（163 条） | 17 |


## 下一步

库内去重见 [04_SpringerLink_deduplicated.xlsx](../../02_within-database/04_SpringerLink_deduplicated.xlsx)（333 → 107）。
