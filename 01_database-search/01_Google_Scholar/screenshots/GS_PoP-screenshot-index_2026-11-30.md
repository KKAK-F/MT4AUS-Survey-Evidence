# Google Scholar（PoP）13 组检索界面截图索引

> 以下为采集时的记录。历史日志、脚本及已排除文件可能未随包提供。当前文件路径见[文件名对照表](../../../filename-map.csv)。

归档日期：2026-11-30
目录：`01_Google_Scholar/screenshots/`，正式证据 **13 张，13 组各 1 张**。

来源：用户 2026-11-30 提供的 14 张截图（微信临时目录 3 张 + 系统剪贴板截图 11 张），
加上此前并行会话已归档的 1 张 C02 返工后截图。按用户指示「检索式重复的两个一样的只保留一个」
去重后为 13 张，与 13 个 GS 原始结果 CSV 一一对应。

---

## 1. 这批截图是什么、不是什么

**是**：Harzing's Publish or Perish 8.20.5889.9811（Windows GUI）的 `My searches` 列表与
`Google Scholar search` 面板。每张可辨认：Keywords 检索式、`Years 0 – 2026`、
`Maximum results 200`、Include `CITATIONS` / `Patents` 勾选状态、`Papers` 保存条数、
`Search date` / `Cache date`、结果列表前若干条，以及右侧 Citation metrics。

**不是**：Google Scholar 网页结果页截图，**不含页面 `About N results` 命中总数**。

因此：

- A4「命中总数截图证据」对 GS **仍未取得**；2026-11-30 已确认接受「**留空 + 书面说明**」的决策不变。
- 日志「逐检索详情」的页面命中总数列继续留空，**不得把 PoP 的 `Papers = 200 / 159` 当作页面命中数**反推填写。
- 截图**只作检索过程证据，不作数据源**：不改 GS 2559 条、全包 5035 条，不改任何 CSV、不改日志数字。

---

## 2. 逐组对照（13 组 × 1 张）

| 检索编号 | 主题 | 截图文件 | 界面 Papers | 原始 CSV 行数 | 一致性 |
|---|---|---|---|---|---|
| C01 | 自动驾驶 | `GS_C01_autonomous-driving_PoP-interface_2026-11-30.png` | 200 | 200 | ✓ |
| C02 | 无人机（**返工后**） | `GS_C02_UAV_PoP-search_2026-11-30.png` | 200 | 200 | ✓ |
| C03 | 无人地面系统 | `GS_C03_unmanned-ground-systems_PoP-interface_2026-11-30.png` | 200 | 200 | ✓ |
| C04 | 自主水下系统 | `GS_C04_autonomous-underwater-systems_PoP-interface_2026-11-30.png` | 200 | 200 | ✓ |
| C05 | 具身智能体 | `GS_C05_embodied-agents_PoP-interface_2026-11-30.png` | 200 | 200 | ✓ |
| C06 | 无人系统与集群 | `GS_C06_unmanned-systems-and-swarms_PoP-interface_2026-11-30.png` | 200 | 200 | ✓ |
| S01 | 规划任务 | `GS_S01_planning-tasks_PoP-interface_2026-11-30.png` | 200 | 200 | ✓ |
| S02 | 导航定位 | `GS_S02_navigation-and-localization_PoP-interface_2026-11-30.png` | 200 | 200 | ✓ |
| S03a | 感知识别 | `GS_S03a_perception-and-recognition_PoP-interface_2026-11-30.png` | 200 | 200 | ✓ |
| S03b | 交通标志识别 | `GS_S03b_traffic-sign-recognition_PoP-interface_2026-11-30.png` | **159** | **159** | ✓ |
| S04 | 传感器 | `GS_S04_sensors_PoP-interface_2026-11-30.jpg` | 200 | 200 | ✓ |
| S05 | 运动控制 | `GS_S05_motion-control_PoP-interface_2026-11-30.png` | 200 | 200 | ✓ |
| E00 | 方法补漏 | `GS_E00_supplementary-methods_PoP-interface_a_2026-11-30.png` | 200 | 200 | ✓ |

界面 `Search date` 集中在 **2026/11/24–11/25**，C02 为 **2026/11/30**（返工后重跑）；
逐组精确日期与 `Cache date` 见各图 `My searches` 列表对应行。
检索式全文以 `query_plan.json` 的「检索式（PoP Keywords ）」为登记口径，
各组 Keywords 框可视文字与该登记式对应（个别词形差异见第 4 节）。

---

## 3. 三处口径的直接佐证

1. **12 × 200 + 159 = 2559**：S03b 界面 `Papers = 159`，其余 12 组均为 200，
   与 13 个 CSV 行数逐组吻合，合计 2559。这也解释了此前「不得用 200 / 159 反推页面命中数」的由来 ——
   200 / 159 是**实际保存条数**，不是 GS 页面声明的命中总数。
2. **时间窗口径**：每张图都可见 `Years 0 – 2026`（未设起始年）与 `Maximum results 200`；
   Citation metrics 的 Publication years 起点多为 1985 / 1991 / 1996 / 2004 等，明显早于 2016。
   这是 **658 条早于 2016、79 条年份为空**仍落在 2559 条内的直接原因。
   按 2026-11-30 决策：**按原始包口径标注交付，不重跑、不逐条剔除、不删除任何原始行**；
   2559 只能表述为「实际保存条数（未去重）」，不得写成「2016-01-01—2026-10-31 范围内结果」。
3. **同形异义噪声的来源**：`metamorphic` 为裸词且以 OR 串接，GS 为全字段全文检索。
   S02 / C02 等组的结果列表可见大量地质学「变质（岩）」条目、章节标题及 2026 年专利
   （如 `Dynamic topological control of…` / US Patent App.、海冰地球物理章节等），
   与 `GS_2026_待补证据题名清单_2026-11-30.csv` 中 17 个题名 / 21 行「两源均未命中」的性质一致。
   这些是**检索式真实命中**（21/21 均可在原始 CSV 反查到），不是核验过程中新增或编造的记录；
   判定不相关并剔除属 02 TAK 筛选（B 档），A 档不执行。

---

## 4. 检索式词形差异（待人工放大核对，本轮未改动任何文件）

截图 Keywords 框字号较小，以下仅为**可视文字与 `query_plan.json` 登记式的差异提示**，
不作为已确认结论：

- **C06**：截图末词似为 `"swarm robots"`，登记式为 `"swarm robotics"`；截图似未含 `"autonomous system"` 单数形式。
- **C03**：截图含 `"grounded mobile robot"`，登记式为 `"unmanned ground vehicle" / "unmanned ground vehicles"`。
- **S03b**：截图为无连字符的 `"traffic sign recognition"` / `"traffic light recognition"`，
  登记式另含 `"traffic-sign recognition"` / `"traffic-light recognition"` 连字符写法。
- **C01**：截图式子可视部分较登记式略短，可能因输入框横向截断。

**本轮未据此修改** `query_plan.json`、`00_检索日志.xlsx`、`00_Search_Protocol.md` 或任何结果文件。
若需以截图为准更正登记式，须人工放大核对后单独处理并留痕。

---

## 5. 排除的 2 张（未永久删除）

移出正式证据目录，现存 `01_Google_Scholar/screenshots/_排除_重复检索式_2026-11-30/`；
原始文件仍在微信临时目录 / 系统剪贴板目录，可随时恢复。

| 文件 | 排除原因 |
|---|---|
| `GS_E00_方法补漏_PoP界面证据_b_2026-11-30.png` | 与保留的 `…_a_…` 为**同一检索式、同一批结果**（Papers 200 / Citations 5430 / 2026-11-25）；按用户 2026-11-30 指示「两个一样的只保留一个」保留 a（a 的选中行、Keywords、Citation metrics 三者一致，无歧义）。 |
| `GS_C02_无人机_PoP界面证据_2026-11-30.png` | 检索式与保留的 C02 证据相同，但属**返工前批次**（Search date 11-24、Citations 4969）；交付的 `C02_UAV.csv` 已替换为 **11-30 返工后**结果（Search date 2026/11/30、Citations 4677），故只保留与最终交付一致的返工后截图。 |

---

## 6. 边界与未改动项

- **未改** `00_检索日志.xlsx`（2026-11-30 15:43 已保存）。「逐检索详情」截图列维持留空：
  该列原设计指向「结果页命中总数截图」，本批为 PoP 界面证据，性质不同。
  如需把 13 组截图路径回填该列，须另行授权后逐组填写。
- **未改** `00_原始记录汇总.csv`（5035 行）、GS 13 个原始 CSV（2559 行）、
  `00_GS_2026_原始记录日期核验表_行级303条.csv`（303 行 / 21 行「无法核验」）、
  `GS_2026_待补证据题名清单_2026-11-30.csv`（17 题名）。
- **未改** 计数链与复算脚本；`scripts/build_manifest.py` 只扫描 CSV，图片归档不影响 5035 条基线。
- 三个日期口径仍按用户决定**留待最终交付时由师姐认定**，本轮不拍板。
