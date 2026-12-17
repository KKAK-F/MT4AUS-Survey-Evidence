# 03 IEEE Xplore

> English version: [README.md](README.md)

IEEE 这一库共 **13 组、154 条**。检索字段 `All / All Metadata`，检索式为 `("metamorphic testing" OR "metamorphic relation") AND (该组主题词)`。条数不多，但**年份筛选的可信度是全包最弱的一环**，读的时候要注意下面的口径说明。

## 文件清单

| 文件 | 说明 |
|---|---|
| 10 个 28 列原生导出 CSV（C01–C06、S01、S02、S03a、S03b） | IEEE 原生导出列：`Document Title, Authors, Author Affiliations, Publication Title, Date Added To Xplore, Publication Year, Volume, Issue, Start Page, End Page, Abstract, ISSN, ISBNs, DOI, Funding Information, PDF Link, Author Keywords, IEEE Terms, Mesh_Terms, Article Citation Count, Patent Citation Count, Reference Count, License, Online Date, Issue Date, Meeting Date, Publisher, Document Identifier` |
| 3 个 6 列页面整理 CSV（E00、S04、S05） | 只保留 `Title, Authors, Publication, Year, URL, Note`，是从结果页手工/脚本整理的记录，**不是**原生导出 |
| `screenshots/` | 15 张：13 组各 1 张总结果页，另有「示例检索总结果（用户提供）」与「S03b 完整结果」各 1 张 |

## 逐组对照

| 编号 | 主题 | 条数 | 文件形态 | 日期覆盖状态 |
|---|---|---:|---|---|
| C01 | 自动驾驶 | 73 | 原生 28 列 | 年份控件最低显示 2018，2016–2017 未确认覆盖 |
| C02 | 无人机 | 14 | 原生 28 列 | Year facet 显示 2017–2026，2016 覆盖待确认 |
| C03 | 无人地面系统 | 9 | 原生 28 列 | 同上，页面年份范围非目标口径 |
| C04 | 自主水下系统 | 1 | 原生 28 列 | 时间筛选状态不明确，Year facet 显示 2025 |
| C05 | 具身智能体 | 2 | 原生 28 列 | 年份覆盖待核验 |
| C06 | 无人系统与集群 | 9 | 原生 28 列 | Year facet 显示 2017–2025 |
| S01 | 规划与预测 | 3 | 原生 28 列 | 页面自动显示 2019–2026 |
| S02 | 导航与定位 | 4 | 原生 28 列 | Year facet 显示 2023–2026 |
| S03a | 视觉感知(1) | 22 | 原生 28 列 | 2016–2026 目标范围待最终核验 |
| S03b | 视觉感知(2) | 2 | 原生 28 列（2026-11-30 补录） | `Applying` 按钮禁用，筛选是否生效未确认；2 条为 2021 / 2023 年，均在截止日前 |
| S04 | 激光雷达与融合 | 11 | **6 列页面整理** | Year 面板自动显示 2019–2026，`Apply` 禁用 |
| S05 | 控制与端到端 | 1 | **6 列页面整理** | Year 面板显示 2017–2017，`Apply` 禁用 |
| E00 | 方法补漏 | 3 | **6 列页面整理** | Year 面板显示 2017–2022，`Apply` 禁用 |
| | **合计** | **154** | 139 条原生 + 15 条页面整理 | |

## 口径说明（重要）

1. **IEEE 的年份筛选没能真正锁到 2016-01-01—2026-10-31。** 站点 Year 控件的最低可选起始年显示为 2018，部分组的 `Apply` 按钮禁用、面板自动带出一个范围值。因此本库的 154 条应表述为「按站点当时可用控件检索所得」，**不能**写成「严格限定在 2016–2026-10-31 的结果」。
2. **超过一半的组条数在个位数**（C04 1 条、S05 1 条、C05 2 条、S03b 2 条、S01 3 条、E00 3 条），这是 IEEE 全文库里 `metamorphic + AUS 主题词` 的真实稀疏度，不是抓取失败。S03b 当初因导出需登录而只有截图，2026-11-30 补入 2 条原生 28 列记录，日志旧值 152 已修正为 154。
3. **15 条页面整理记录缺摘要与 DOI 字段**（S04、S05、E00）。这 15 条只能用标题 + URL 回溯，做引文核验时要多一步。
4. 逐组精确日期复核已完成，未发现晚于 2026-10-31 的记录。

## 下一步

库内去重见 [03_IEEE_deduplicated.xlsx](../../02_within-database/03_IEEE_deduplicated.xlsx)（154 → 81）。
