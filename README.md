# MT4AUS Search Delivery — Evidence Package

> 中文版：[README.zh-CN.md](README.zh-CN.md)

This repository is the literature-search and screening evidence package for a survey on **metamorphic testing (MT) for autonomous and unmanned systems (AUS)**. The material is organized along the pipeline — six-database search → within-database deduplication → cross-database deduplication → title screening → classification — and can be read on its own: every path below points inside the package, and every number in the count chain can be recomputed from the files here.

- Search cut-off: **2026-10-31**
- Package date: 2026-11-30 (the snowballing sheet was updated on 2026-12-10)
- Scope: the complete raw search results, plus the deduplication, screening and classification stages. Quality assessment and quantitative analysis are not included.

## Count chain

| Stage | Records | Entry file |
|---|---:|---|
| Raw hits, six databases (not deduplicated) | 5035 | `01_六库原始结果与截图/` (77 result sets; ScienceDirect C05 returned zero hits) |
| Within-database deduplication | 2939 | `02_去重结果/01`–`06` |
| Cross-database deduplication | 2125 | `02_去重结果/07_六库库间去重_汇总.xlsx` |
| Title / keyword / type screening | 137 candidates; 41 marked for removal, 96 retained | `02_去重结果/08_题目关键词初筛_测试与AUS相关.xlsx` |
| Snowballing candidates | 8 | `02_去重结果/09_snowrolling.xlsx` |
| Final set, fully classified | 97 | `10_最终结果.xlsx`, `10_论文分类.xlsx` |

Breakdown:

- Raw 5035 = Google Scholar 2559 + ACM 1601 + IEEE Xplore 154 + SpringerLink 333 + ScienceDirect 344 + arXiv 44
- Within-database 2939 = GS 1934 + ACM 632 + IEEE 81 + SpringerLink 107 + ScienceDirect 154 + arXiv 31 (2096 removed)
- Cross-database deduplication merges a further 814 → 2125
- Final 97 by source: Google Scholar 55 + IEEE Xplore 42

## Layout

- `01_六库原始结果与截图` — raw hits per database

    - Result files and result-page screenshots for each of the six databases, neither deduplicated nor screened; one subfolder per database, plus one aggregated workbook per database.

- `02_去重结果` — deduplication and screening

    - `01`–`06`: within-database deduplication, one workbook per database; the row count is that database's unique-record count.
    - `07_六库库间去重_汇总.xlsx`: the 2125 unique records after cross-database merging, with duplicate-group IDs, group sizes, a keep flag and merge provenance.
    - `08_题目关键词初筛_测试与AUS相关.xlsx`: the 137 candidates drawn from the 2125, each with a removal reason, a Chinese title translation and keywords.
    - `09_snowrolling.xlsx`: 8 papers present in the 2026-09-22 manual list but missing from the screening sheet, kept as the seed set for forward/backward snowballing.

Process files at the root:

| File | Description |
|---|---|
| `00_交付说明.md` / `.html` | One-page delivery note: how each database was searched, how far the work got, open gaps. It was written at the end of the search stage (its "search stage only" scope predates deduplication, screening and classification); for later stages rely on `02_去重结果/README.md` and this file |
| `00_检索日志.xlsx` | Four sheets: `命中汇总` (six databases + total), `逐检索详情` (78 searches × 17 columns), `检索式与范围` (78 searches × 13 columns, with the actual query strings and the file each one produced), `原始记录` (5035 records × 15 columns) |
| `00_GS_2026_原始记录日期核验表_行级303条.csv` | Row-level date verification of the 303 Google Scholar records labelled 2026 (28 columns); 21 rows (17 titles) resulted in "cannot verify" |
| `10_最终结果.xlsx` | The 97 final papers (173 columns, retaining each database's native fields so any record can be traced back) |
| `10_论文分类.xlsx` | The same 97 papers with four classification dimensions |
| `论文分类readme.txt` | Label codebook (PE/PD/PL/DE/SY, D/G/S/LLM, level 1–4) |

## Reading guide

**Step 1 — the search protocol.** Open `00_检索日志.xlsx` and read `命中汇总`: one row per database with field, time window, page hits and saved records. `检索式与范围` then gives, per search, the query as actually submitted, the field used and the file it produced. The generic query is `("metamorphic testing" OR "metamorphic relation") AND (topic terms)`, and 13 topic groups × 6 databases = 78 searches.

| Database | Field / method | Time window | Records per search | Saved |
|---|---|---|---|---:|
| Google Scholar | Publish or Perish, bare-term Keywords | Years 0–2026 (year box) | capped at 200 (S03b: 159) | 2559 |
| ACM Digital Library | All (Full-Text Collection) | 2016-01-01 – 2026-10-31 | all | 1601 |
| IEEE Xplore | All / All Metadata | target 2016-01-01 – 2026-10-31 | all | 154 |
| SpringerLink | site-wide search box | 2016–2026 (year filter) | all | 333 |
| ScienceDirect | Quick Search (query simplified to fit the boolean limit) | 2016-01-01 – 2026-10-31 | all | 344 |
| arXiv | `all` field + `submittedDate` | 2016-01-01 – 2026-10-31 (exact days) | all | 44 |
| **Total** | **6 databases × 13 groups = 78 searches** | | | **5035** |

**Step 2 — check the raw results.** Start at `01_六库原始结果与截图/README.md`; each database README has a per-search table with the search ID, record count, result file and screenshot.

**Step 3 — follow the deduplication.** `02_去重结果/README.md` explains how the two deduplication levels connect (5035 → 2939 → 2125), and how the `库间重复组ID / 库间重复记录数 / 库间保留` columns of workbook `07` let you reconstruct every merge.

**Step 4 — screening and classification.** In `08`, the `删除原因` column is the human screening trail (41 entries). `10_最终结果.xlsx` and `10_论文分类.xlsx` are the final 97, with identical record IDs. Label distribution:

| Dimension | Labels and counts |
|---|---|
| Target module and test level (PE perception / PD prediction / PL planning / DE decision / SY system) | PE 47 (incl. combinations), PL 19, SY 25, unlabelled 7 |
| MR generation technique (D domain patterns / G generative / S search-based / LLM) | D 71 (incl. one D+LLM), G 4, S 7, LLM 3, unlabelled 12 |
| MR construction (third dimension: Gen / Geo / Srch) | Gen 28, Geo 17, Srch 9, unlabelled 43 |
| MT role level (level 1–4) | level 1 in 55 papers, level 2 in 32, level 3 in 10, level 4 in 15, unlabelled 10 |

## Reading the workbooks programmatically

Three layout details will otherwise throw your row counts off:

1. **Headers are not in row 1.** The six per-database aggregates and workbook `07` use rows 1–4 for title/blank rows, row 5 for the header, records from row 6. `10_最终结果.xlsx` and `10_论文分类.xlsx` have their header in row 4 and records from row 5.
2. **Long runs of empty rows follow the records.** In `10_*.xlsx` the sheet dimension is far larger than the record count (leftover formatting); filter on the merge ID column (`M000001`-style) to get the 97 papers.
3. **The ID column moves.** In `10_*` the ID is column A; in `07` and `08` it is column B (`08` puts `删除原因` in column A).

## Caveats

These determine how the numbers should be read — please do not skip them.

1. **The Google Scholar figure 2559 is "records actually saved (not deduplicated)", not "hits within 2016-01-01 – 2026-10-31".** The year box was set to Years 0–2026, so the 2559 include 658 records older than 2016, 79 with an empty year, and 303 labelled only 2026 (see the row-level verification CSV at the root). Per the 2026-11-30 decision the package is delivered as-is: no re-run, no row-by-row exclusion, no deletion.
2. **Google Scholar has no page-level hit count.** PoP only reports saved records (200 / 159), so the "page hits" column stays empty for GS; do not back-fill it with 200.
3. **Three date conventions are still undecided**: which date field governs, whether arXiv `submitted` counts as publication, and how online-first or placeholder dates are treated. This affects the 303 GS records labelled 2026 and the 7 late ScienceDirect records.
4. **ACM S02 shows live-index fluctuation.** The result count oscillated between 575 and 574 during collection; 12 pages were captured (574 records), minus 5 page-boundary duplicates and 9 records past the cut-off, leaving 560 saved. The gap between the 569 unique records and the 574 shown cannot be recovered from the saved pages, so the package must not claim "all 574 saved".
5. **IEEE's year control bottoms out at 2018**, so coverage of 2016–2017 cannot be confirmed on the site. For S04, S05 and E00 the CSV was assembled from the result pages and is not a native IEEE export.
6. **Zero-hit searches are kept, including empty files**: ScienceDirect C05 (embodied agents) returned 0 hits and has no result file; arXiv S03b, S04 and S05 also returned 0, with header-only CSVs and empty XML responses retained.
7. **Deduplication uses normalised titles only** (lower-cased, punctuation stripped, whitespace collapsed) and does not merge versions: an arXiv preprint and its published version count as two records, with version judgement deferred to the `删除原因` column of the screening sheet.

## Citation

If you cite this package, please state the cut-off date (2026-10-31), the six-database scope and the per-stage counts; the entry file and sheet name for every stage are given above, so a reviewer can reproduce each figure.
