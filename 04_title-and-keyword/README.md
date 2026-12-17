# 04 · Title and keyword screening

[中文](README.zh-CN.md) · [Cross-database records](../03_cross-database/README.md) · [Snowballing](../05_snowballing/README.md)

[title-and-keyword-screening.xlsx](title-and-keyword-screening.xlsx) lists **137 candidates** selected by title, keywords and document type. Every ID appears in [cross-database-deduplication.xlsx](../03_cross-database/cross-database-deduplication.xlsx). The screening workbook contains no individual decisions for the other 1,988 records.

On `Summary Data`, row 5 contains the headers. Column A is `Merged Record ID`, F is `Title`, G is `Title Chinese Translation` and H is `Keywords`. In [full_text_and_note.xlsx](../06_full-text/full_text_and_note.xlsx), column A (`Exclusion Reason`) contains 41 notes and 96 blank cells.

[included-studies.xlsx](../06_full-text/included-studies.xlsx) contains all 96 records with blank notes, plus two records with notes, `M000009` and `M000093`. Filtering for blank notes alone would miss these two studies.
