# 01 六库原始结果与截图

> English version: [README.md](README.md)

本目录是**检索阶段的全量原始命中**：13 个检索组 × 6 个数据库 = 78 组，共 5035 条记录，全部未去重、未筛选。各组文件名中的检索编号（C01–C06、S01、S02、S03a、S03b、S04、S05、E00）对应汇总表的 `检索批次` 列。

## 目录结构

- 六个库的子目录（`01_Google_Scholar` … `06_arXiv`）

    - 各组结果文件 + `screenshots/` 结果页截图；Google Scholar 另有 `pop_export/`（Publish or Perish 原生 `.pxa` 会话文件）。

- 六个库级汇总工作簿（[01_Google_Scholar_raw-records.xlsx](01_Google_Scholar_raw-records.xlsx) … [06_arXiv_raw-records.xlsx](06_arXiv_raw-records.xlsx)）

    - 把该库 13 组结果纵向拼成一张表，便于整库浏览与机器读取。

## 库级汇总工作簿的固定结构

六个汇总工作簿的版式一致，用脚本读表时注意：

| 行 | 内容 |
|---|---|
| 第 1 行 | 空 |
| 第 2 行 | 标题（如「Google Scholar 检索结果汇总」） |
| 第 3 行 | 「汇总数据」 |
| 第 4 行 | 空 |
| 第 5 行 | 表头 |
| 第 6 行起 | 记录，一库一表、按检索编号排序 |

因此记录数 = 总行数 − 5。各库记录数：Google Scholar 2559、ACM 1601、IEEE 154、SpringerLink 333、ScienceDirect 344、arXiv 44。

## 六库对照

| 子目录 | 记录数 | 生效检索字段 | 结果文件形态 | 截图 |
|---|---:|---|---|---:|
| `01_Google_Scholar` | 2559 | PoP Keywords（裸词式） | 13 个 PoP 原生 CSV + 13 个 `.pxa` 会话 | 13 |
| `02_ACM` | 1601 | All（Full-Text Collection） | 13 个结构化整理 CSV | 13 |
| `03_IEEE` | 154 | All / All Metadata | 13 个原生或页面整理 CSV（28 列） | 15 |
| `04_SpringerLink` | 333 | 全站检索框 | 13 个整理 CSV + 17 个结果页 HTML 快照 | 13 |
| `05_ScienceDirect` | 344 | Quick Search | 12 组 CSV + 12 组原生 RIS | 13 |
| `06_arXiv` | 44 | `all` + `submittedDate` | 13 个 CSV + 12 个 Export API XML 响应 | 14 |

78 组里有 1 组没有结果文件：ScienceDirect C05（具身智能体）0 命中。所以正式结果文件按「组 × 库」计为 **77 个**（同一组的 CSV / RIS / XML 视为同一结果的不同格式，截图另计）。

## 阅读顺序建议

1. 先读同级的 `01_Google_Scholar`、`02_ACM` … `06_arXiv` 各自的 README，那里有逐组条数、检索式摘要与文件名对照。
2. 再看各库 `screenshots/` 里的 README，确认「文件里的条数」与「页面上显示的条数」是什么关系。
3. 需要整库汇总时用 `0X_xxx_raw-records.xlsx`；需要逐组原样数据时用子目录里的原始结果文件——汇总表只是拼接，不改变任何字段值。

## 口径提示

- 这里的一切数字都是**未去重命中**，不能与 `../02_within-database/` 的行数混用。
- Google Scholar 的条数是「实际保存条数」（PoP 上限 200，S03b 为 159），不是页面声明的命中总数。
- 结果文件与截图之间可能存在**技术性差异**（分页抖动、站点索引波动），各库 README 已逐项写明，差异不做静默抹平。
