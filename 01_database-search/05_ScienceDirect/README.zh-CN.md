# 05 ScienceDirect

> English version: [README.md](README.md)

ScienceDirect 这一库共 **12 组有结果、344 条**（C05 零命中，无结果文件）。检索走 `Quick Search`，布尔式在站点上限内做了简化：

- C01–C06：`("metamorphic testing" OR "metamorphic relation" OR "metamorphic relations" OR metamorphic) AND (该组主题词)`
- S01–S05、S03b：`metamorphic AND ("autonomous vehicle" OR "unmanned system" OR "mobile robot") AND (该组主题词)`
- E00：`("metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing")`

## 文件清单

| 文件 | 说明 |
|---|---|
| 12 个 `…_results_….csv` / `…_page-export-with-date-checks_….csv` | 11 列整理表：[05_ScienceDirect_raw-records.xlsx](../05_ScienceDirect_raw-records.xlsx) 中对应的 F–P 列为 `No., Title, Authors, Publication Year, Publication Date (RIS Raw Field), DOI, Original URL, Publication / Source, Document Type, Inclusion Scope (through 2026-10-31), Notes` |
| 12 个 `.ris` | 站点原生的 RIS 引文导出，与 CSV 逐条对应（`TY  -` 记录数 = CSV 行数） |
| `screenshots/` | 13 张结果页截图 + 1 份截图索引 |

## 逐组对照

| 编号 | 主题 | 条数 | RIS | 备注 |
|---|---|---:|---|---|
| C01 | 自动驾驶 | 72 | 72 | — |
| C02 | 无人机 (UAV) | 26 | 26 | — |
| C03 | 无人地面系统 (UGV) | 7 | 7 | — |
| C04 | 自主水下系统 (AUV) | 1 | 1 | — |
| C05 | 具身智能体 | **0** | — | 零命中，未生成结果文件 |
| C06 | 无人系统与集群 | 25 | 25 | — |
| S01 | 规划与预测 | 35 | 35 | — |
| S02 | 导航与定位 | 76 | 76 | — |
| S03a | 视觉感知(1) | 38 | 38 | — |
| S03b | 视觉感知(2) | 1 | 1 | — |
| S04 | 激光雷达与融合 | 30 | 30 | — |
| S05 | 控制与端到端 | 27 | 27 | — |
| E00 | 方法补漏 | 6 | 6 | — |
| | **合计** | **344** | **344** | |

## 关于 C05 的空缺

C05（具身智能体）在 ScienceDirect 上命中 0 条，所以本目录只有 C05 的截图、没有 C05 的 CSV / RIS。这不是漏交付：日志中该组命中列留空并注明「0 命中、无 CSV」，并且经过一次复核确认。

## 下一步

库内去重见 [05_ScienceDirect_deduplicated.xlsx](../../02_within-database/05_ScienceDirect_deduplicated.xlsx)（344 → 154）。
