# 05 ScienceDirect

> English version: [README.md](README.md)

ScienceDirect 这一库共 **12 组有结果、344 条**（C05 零命中，无结果文件）。检索走 `Quick Search`，布尔式在站点上限内做了简化：

- C01–C06：`("metamorphic testing" OR "metamorphic relation" OR "metamorphic relations" OR metamorphic) AND (该组主题词)`
- S01–S05、S03b：`metamorphic AND ("autonomous vehicle" OR "unmanned system" OR "mobile robot") AND (该组主题词)`
- E00：`("metamorphic exploration" OR "metamorphic monitoring" OR "metamorphic fuzzing" OR "metamorphic model-based testing")`

## 文件清单

| 文件 | 说明 |
|---|---|
| 12 个 `…_结果表_…csv` | 11 列整理表：`序号, 论文标题, 作者, 发表年份, 出版日期（RIS原始字段）, DOI, 原始链接, 刊物/来源, 文献类型, 截至2026-10-31纳入范围, 备注` |
| 12 个 `.ris` | 站点原生的 RIS 引文导出，与 CSV 逐条对应（`TY  -` 记录数 = CSV 行数） |
| `screenshots/` | 13 张结果页截图 + 1 份截图索引 |

## 逐组对照

| 编号 | 主题 | 条数 | RIS | 备注 |
|---|---|---:|---|---|
| C01 | 自动驾驶 | 72 | 72 | 含 2 条晚于截止日的记录，仍按原始保存计 |
| C02 | 无人机 (UAV) | 26 | 26 | — |
| C03 | 无人地面系统 (UGV) | 7 | 7 | — |
| C04 | 自主水下系统 (AUV) | 1 | 1 | — |
| C05 | 具身智能体 | **0** | — | 零命中，未生成结果文件（2026-11-30 复核确认不是漏记） |
| C06 | 无人系统与集群 | 25 | 25 | — |
| S01 | 规划与预测 | 35 | 35 | — |
| S02 | 导航与定位 | 76 | 76 | 含 1 条 2026-12-01 发表，CSV 中已标超出范围 |
| S03a | 视觉感知(1) | 38 | 38 | 含 1 条晚于截止日 |
| S03b | 视觉感知(2) | 1 | 1 | — |
| S04 | 激光雷达与融合 | 30 | 30 | — |
| S05 | 控制与端到端 | 27 | 27 | — |
| E00 | 方法补漏 | 6 | 6 | 含 1 条晚于截止日 |
| | **合计** | **344** | **344** | |

## 344 与 337 两个口径

这一库有 **7 条记录晚于 2026-10-31** 但仍在原始结果里，因此包里同时存在两个数：

- **344** = 原始保存数（含 7 条超期），检索日志与全包 5035 都按这个口径。
- **337** = 日期范围内的记录数；若按 337 计，全包合计为 5028。

7 条的标记写在 CSV 的「截至2026-10-31纳入范围」与「备注」列，已定位的分布是 C01 2 条、S02 1 条、S03a 1 条、E00 1 条。**原始行不删**，两个口径同时保留，最终以哪个口径入稿待定（见根目录 README「口径与已知缺口」）。

## 关于 C05 的空缺

C05（具身智能体）在 ScienceDirect 上命中 0 条，所以本目录只有 C05 的截图、没有 C05 的 CSV / RIS。这不是漏交付：日志中该组命中列留空并注明「0 命中、无 CSV」，2026-11-30 做过一次复核确认。

## 下一步

库内去重见 [05_ScienceDirect_deduplicated.xlsx](../../02_within-database/05_ScienceDirect_deduplicated.xlsx)（344 → 154）。
