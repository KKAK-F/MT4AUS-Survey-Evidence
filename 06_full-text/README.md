# 06 · Full-text review and classification

[中文](README.zh-CN.md) · [Snowballing](../05_snowballing/) · [Repository overview](../README.md)

The [included studies](included-studies.xlsx) and [classification workbook](study-classification.xlsx) list **106 distinct titles in identical order**. Both use row 4 for headers. Count populated titles in column F from row 5 onward.

| Rows | Source | How to match | Count |
|---|---|---|---:|
| 5–102 | Google Scholar (56) and IEEE Xplore (42) | Merged ID in column A | 98 |
| 103–110 | Snowballing | `snowrolling` in column D and title in F | 8 |

Columns H–K of the classification workbook cover target module and testing level, metamorphic relation generation technique, construction method and the role of metamorphic testing. The [codebook](classification-codebook.txt) defines the module, technique and role labels. It leaves the construction abbreviations `Gen`, `Geo` and `Srch` undefined.

This folder contains selection outcomes and coding. The package contains no paper PDFs, separate full-text exclusion log or quality scores.
