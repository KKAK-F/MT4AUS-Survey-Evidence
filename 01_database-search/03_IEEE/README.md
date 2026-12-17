# 03 IEEE Xplore

> 中文版：[README.zh-CN.md](README.zh-CN.md)

IEEE contributes **13 searches, 154 records**. The field was `All / All Metadata`, the query `("metamorphic testing" OR "metamorphic relation") AND (topic terms)`. The record count is small, but **the year filter is the weakest link in the whole package** — see the caveats below.

## Files

| File | Description |
|---|---|
| 10 native 28-column CSVs (C01–C06, S01, S02, S03a, S03b) | Native IEEE export columns: `Document Title, Authors, Author Affiliations, Publication Title, Date Added To Xplore, Publication Year, Volume, Issue, Start Page, End Page, Abstract, ISSN, ISBNs, DOI, Funding Information, PDF Link, Author Keywords, IEEE Terms, Mesh_Terms, Article Citation Count, Patent Citation Count, Reference Count, License, Online Date, Issue Date, Meeting Date, Publisher, Document Identifier` |
| 3 six-column CSVs (E00, S04, S05) | Only `Title, Authors, Publication, Year, URL, Note`; assembled from the result pages, **not** native exports |
| `screenshots/` | 15 files: one result page per search, plus "example result page (user-supplied)" and "S03b full results" |

## Per-search details

| ID | Topic | Records | File form | Date-filter status |
|---|---|---:|---|---|
| C01 | Autonomous driving | 73 | native 28 cols | year control shows 2018 as earliest; 2016–2017 coverage unconfirmed |
| C02 | UAV | 14 | native 28 cols | Year facet shows 2017–2026; 2016 coverage unconfirmed |
| C03 | Unmanned ground systems | 9 | native 28 cols | as above; page year range does not match the target window |
| C04 | Autonomous underwater systems | 1 | native 28 cols | filter state unclear; Year facet shows 2025 |
| C05 | Embodied agents | 2 | native 28 cols | year coverage to be verified |
| C06 | Unmanned systems and swarms | 9 | native 28 cols | Year facet shows 2017–2025 |
| S01 | Planning and prediction | 3 | native 28 cols | page auto-shows 2019–2026 |
| S02 | Navigation and localisation | 4 | native 28 cols | Year facet shows 2023–2026 |
| S03a | Perception (1) | 22 | native 28 cols | 2016–2026 target range still to be confirmed |
| S03b | Perception (2) | 2 | native 28 cols (added 2026-11-30) | `Applying` button disabled, filter effect unconfirmed; the 2 records are 2021 / 2023, both before the cut-off |
| S04 | LiDAR and fusion | 11 | **6-col, page-assembled** | Year panel auto-shows 2019–2026, `Apply` disabled |
| S05 | Control and end-to-end | 1 | **6-col, page-assembled** | Year panel shows 2017–2017, `Apply` disabled |
| E00 | Method variants | 3 | **6-col, page-assembled** | Year panel shows 2017–2022, `Apply` disabled |
| | **Total** | **154** | 139 native + 15 page-assembled | |

## Caveats (important)

1. **The IEEE year filter could not be locked to 2016-01-01 – 2026-10-31.** The site's Year control shows 2018 as the earliest selectable start year, and in several searches `Apply` was disabled while the panel auto-filled a range. The 154 records must therefore be described as "what the site's controls returned at the time", **never** as "results strictly limited to 2016 – 2026-10-31".
2. **Most searches are in single digits** (C04 1, S05 1, C05 2, S03b 2, S01 3, E00 3). This is the genuine sparsity of `metamorphic + AUS` in IEEE's full-text index, not a failed capture. S03b initially had only a screenshot because export required login; 2 native 28-column records were added on 2026-11-30, and the stale log value 152 was corrected to 154.
3. **The 15 page-assembled records lack abstracts and DOIs** (S04, S05, E00). They can only be traced by title + URL, which adds a step to any citation check.
4. Per-search date review is complete; no record later than 2026-10-31 was found.

## Next

Within-database deduplication: [03_IEEE_deduplicated.xlsx](../../02_within-database/03_IEEE_deduplicated.xlsx) (154 → 81).
