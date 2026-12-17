# 06 · Full-text review and classification

[中文](README.zh-CN.md) · [Snowballing](../05_snowballing/README.md) · [Repository overview](../README.md)

[full_text_and_note.xlsx](full_text_and_note.xlsx) documents the full-text review of the **137 candidate papers** selected during [title and keyword screening in Stage 04](../04_title-and-keyword/title-and-keyword-screening.xlsx). For each paper excluded after full-text review, the first column (column A, `Exclusion Reason`) records the reason for exclusion.

[included-studies.xlsx](included-studies.xlsx) and [study-classification.xlsx](study-classification.xlsx) contain the same **106 distinct titles** in the same order. Both worksheets have headers in row 4. Count nonblank `Title` values in column F from row 5 onward to verify the total.

| Rows | Source | How to match | Count |
|---|---|---|---:|
| 5–102 | Google Scholar (56) and IEEE Xplore (42) | `Merged Record ID` in column A | 98 |
| 103–110 | Snowballing | `snowrolling` in column D (`Source File`) and `Title` in column F | 8 |

Columns H–K of `study-classification.xlsx` are `Target Moduels and Testing levels`, `MR Generation Technique`, `Generation Method` and `MT Role`, respectively. The [codebook](classification-codebook.txt) explains the module, technique and role labels.
