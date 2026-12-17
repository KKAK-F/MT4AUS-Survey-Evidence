# 01 Google Scholar — Publish or Perish session archive (pop_export)

> 中文版：[README.zh-CN.md](README.zh-CN.md)

This folder holds the **tool-level archive** of the Google Scholar searches: 13 `.pxa` files, i.e. Publish or Perish `My searches` session exports, plus the packaged `pop_export.zip`.

## Contents

| File | Description |
|---|---|
| [C01_autonomous-driving.pxa](C01_autonomous-driving.pxa) … [E00_supplementary-methods.pxa](E00_supplementary-methods.pxa) (13) | Each group's full session: query, `Years 0 – 2026`, `Maximum results 200`, citation metrics and result list; reopening it in PoP restores the panel |
| `pop_export.zip` | The same 13 files, packaged for transfer |

Each `.pxa` corresponds one-to-one with a CSV of the same stem in `../`.

## Purpose and limits

- **Purpose:** first-layer evidence of reproducibility. If a reviewer asks what was actually run and what came back at the time, the `.pxa` restores that state, and `screenshots/` holds a static snapshot of the same state.
- **Not a data source.** All counts come from the CSVs; the list inside a `.pxa` is not used for tallying.
- **No Google Scholar `About N results` count is included** — PoP does not capture it, which is why that column is empty in the search log.

## Opening a session

In PoP, `My searches` → load the `.pxa` to see the Keywords box, the year box, the saved count and citation metrics. To check a query only, [GS_PoP-query-transcription_2026-12-07.md](../screenshots/GS_PoP-query-transcription_2026-12-07.md) is faster.
