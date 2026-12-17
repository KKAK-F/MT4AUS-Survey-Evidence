# 03 IEEE Xplore

> English version: [README.md](README.md)

IEEE 这一库共 **13 组、154 条**。检索字段 `All / All Metadata`，检索式为 `("metamorphic testing" OR "metamorphic relation") AND (该组主题词)`。

## 文件清单

| 文件 | 说明 |
|---|---|
| 10 个 28 列原生导出 CSV（C01–C06、S01、S02、S03a、S03b） | IEEE 原生导出列：`Document Title, Authors, Author Affiliations, Publication Title, Date Added To Xplore, Publication Year, Volume, Issue, Start Page, End Page, Abstract, ISSN, ISBNs, DOI, Funding Information, PDF Link, Author Keywords, IEEE Terms, Mesh_Terms, Article Citation Count, Patent Citation Count, Reference Count, License, Online Date, Issue Date, Meeting Date, Publisher, Document Identifier` |
| 3 个 6 列页面整理 CSV（E00、S04、S05） | 只保留 `Title, Authors, Publication, Year, URL, Note`，是从结果页手工/脚本整理的记录，**不是**原生导出 |
| `screenshots/` | 15 张：13 组各 1 张总结果页，另有「示例检索总结果（用户提供）」与「S03b 完整结果」各 1 张 |

## 逐组对照

| 编号 | 主题 | 条数 | 
|---|---|---:|
| C01 | 自动驾驶 | 73 | 
| C02 | 无人机 | 14 | 
| C03 | 无人地面系统 | 9 | 
| C04 | 自主水下系统 | 1 |
| C05 | 具身智能体 | 2 |
| C06 | 无人系统与集群 | 9 | 
| S01 | 规划与预测 | 3 | 
| S02 | 导航与定位 | 4 | 
| S03a | 视觉感知(1) | 22 | 
| S03b | 视觉感知(2) | 2 | 
| S04 | 激光雷达与融合 | 11 | 
| S05 | 控制与端到端 | 1 |
| E00 | 方法补漏 | 3 | 
| | **合计** | **154** | 


## 下一步

库内去重见 [03_IEEE_deduplicated.xlsx](../../02_within-database/03_IEEE_deduplicated.xlsx)（154 → 81）。
