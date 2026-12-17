# 01 Google Scholar · Publish or Perish 会话存档（pop_export）

> English version: [README.md](README.md)

本目录放的是 Google Scholar 检索的**工具层原始存档**：13 个 `.pxa` 文件，即 Harzing's Publish or Perish 的 `My searches` 会话导出，以及打包的 `pop_export.zip`。

## 里面有什么

| 文件 | 说明 |
|---|---|
| [C01_autonomous-driving.pxa](C01_autonomous-driving.pxa) … [E00_supplementary-methods.pxa](E00_supplementary-methods.pxa)（13 个） | 每组的完整检索会话：检索式、`Years 0 – 2026`、`Maximum results 200`、Citation metrics、结果列表，可在 PoP 中直接打开还原界面 |

`.pxa` 与 [C01_autonomous-driving.csv](../C01_autonomous-driving.csv) 一一对应，文件名主干相同。

## 用途与边界

- **用途**：检索可复现性的第一层证据。`.pxa` 能还原当时的面板状态；`screenshots/` 里的截图则是同一状态的静态快照。

## 打开方式

PoP 菜单 `My searches` → 载入对应 `.pxa`，即可看到 Keywords 框、年份框、保存条数与 Citation metrics。