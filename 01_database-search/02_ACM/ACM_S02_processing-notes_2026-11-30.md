# ACM S02 导航与定位 · 收尾处理说明

> 以下为采集时的记录。历史日志、脚本及已排除文件可能未随包提供。当前文件路径见[文件名对照表](../../filename-map.csv)。

处理日期：2026-11-30。数据来源为本目录 `raw_ax/` 与 `raw_ax_latest/` 下的 12 页 ACM 结果页原始文本，
由 `parse_s02_ax.py` 解析、`finalize_s02.py` 合并，未重新联网抓取。

## 实际检索式（与日志一致）

`("metamorphic testing" OR "metamorphic relation") AND (navigation OR SLAM OR localization OR localisation OR "route planning")`

字段：ACM Full-Text Collection 的 All；站点年份筛选 2016–2026；Latest 排序；每页 50 条。

## 计数链

| 阶段 | 条数 | 说明 |
|---|---|---|
| 站点页面显示 | 575 / 574 | 采集期间实时索引波动，末页显示 551–574 of 574 |
| 12 页实际抓取 | 574 | 前 5 页 250 条 + 第 6–12 页 324 条 |
| 页边界重复 | 5 | 相邻页各抓一次，按 DOI/标题判重，保留首次出现 |
| 唯一记录 | 569 | 574 − 5 |
| 超出截止日 | 9 | `November/December 2026`，月份级日期，晚于 2026-10-31 |
| **正式保存** | **560** | 日期范围内、已去分页重复；未做库内/跨库去重 |

## 页边界重复明细

| 首次 rank | 重复 rank | 标题 |
|---|---|---|
| 200 | 201 | AIAT '25: Proceedings of the 2025 5th International Conference on Artificial Intelligence  |
| 399 | 401 | TestGPT-Server: Automatically Testing Microservices with Large Language Models at ByteDanc |
| 449 | 451 | ReSG: A Data Structure for Verification of Majority-based In-memory Computing on ReRAM Cro |
| 450 | 453 | Improving ML-based information retrieval software with user-driven functional testing and  |
| 550 | 551 | GECCO '23 Companion: Proceedings of the Companion Conference on Genetic and Evolutionary C |

## 必须随交付保留的说明

1. 5 条重复全部落在分页边界，是 ACM 索引在 575/574 之间波动导致的抓取位移，
   属于**分页技术性重复**，不是委托口径中「暂不做库内/跨库去重」所指的文献去重。
2. 569 条唯一记录与站点显示 574 之间的 5 条差额，客观存在且无法从已保存页面文本中补回；
   交付时须写明「站点实时索引波动，保存 569 条唯一记录」，不得宣称 574/575 条全部保存。
3. `ACM_S02_导航与定位_原始结果_全量575条_2026-11-29.csv` 为 0 行废弃占位文件，
   不作为正式结果；`ACM_S02_导航与定位_正式保存前200条_...` 属 200 条上限的历史错误口径，已作废。
4. 全部 CSV 均为 ACM 结果页的**结构化整理**，不是站点原生引文导出（ACM Basic 无批量导出权限）。
5. 原始抓取全量表、重复表、超期表均完整保留，原始记录不删除。
