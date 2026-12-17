# 02 ACM — result-page screenshots (screenshots)

> 中文版：[README.zh-CN.md](README.zh-CN.md)

13 screenshots, one per search, covering all 13 ACM searches. IDs match the CSVs in `../`.

| ID | Screenshot | Page hits | Saved |
|---|---|---:|---:|
| C01 | [ACM_C01_page-02_user-screenshot_2026-11-26.png](ACM_C01_page-02_user-screenshot_2026-11-26.png) | 256 | 255 |
| C02 | [ACM_C02_user-screenshot_2026-11-29.png](ACM_C02_user-screenshot_2026-11-29.png) | 130 | 126 |
| C03 | [ACM_C03_result-count_2026-11-30.jpg](ACM_C03_result-count_2026-11-30.jpg) | 48 | 48 |
| C04 | [ACM_C04_result-count_2026-11-30.jpg](ACM_C04_result-count_2026-11-30.jpg) | 11 | 11 |
| C05 | [ACM_C05_result-count_2026-11-30.jpg](ACM_C05_result-count_2026-11-30.jpg) | 27 | 27 |
| C06 | [ACM_C06_result-count_2026-11-30.jpg](ACM_C06_result-count_2026-11-30.jpg) | 114 | 113 |
| S01 | [ACM_S01_result-count_2026-11-30.jpg](ACM_S01_result-count_2026-11-30.jpg) | 73 | 73 |
| S02 | [ACM_S02_result-count_2026-11-30.jpg](ACM_S02_result-count_2026-11-30.jpg) | 574 | 560 |
| S03a | [ACM_S03a_result-count_2026-11-30.jpg](ACM_S03a_result-count_2026-11-30.jpg) | 196 | 195 |
| S03b | [ACM_S03b_result-count_2026-11-30.jpg](ACM_S03b_result-count_2026-11-30.jpg) | 11 | 11 |
| S04 | [ACM_S04_result-count_2026-11-30.jpg](ACM_S04_result-count_2026-11-30.jpg) | 99 | 98 |
| S05 | [ACM_S05_result-count_2026-11-30.jpg](ACM_S05_result-count_2026-11-30.jpg) | 62 | 62 |
| E00 | [ACM_E00_result-count_2026-11-30.jpg](ACM_E00_result-count_2026-11-30.jpg) | 22 | 22 |

## Naming and purpose

Filenames follow `ACM_<search ID>_<topic>_<evidence type>_<date>`, where `总结果` is the top of the result page (including the Results count) and `第02页` / `用户截图` are supplementary page captures.

They serve three purposes:

1. They evidence the **page hit counts** — the 1623 total in the search log is the sum of these 13 numbers.
2. They explain **hits vs saved**: for C01, C02, C06, S03a and S04 the difference is entirely records past 2026-10-31; S02 additionally has 5 page-boundary duplicates and 9 late records, documented in [ACM_S02_processing-notes_2026-11-30.md](../ACM_S02_processing-notes_2026-11-30.md).
3. They are the visual counterpart to the fact that the CSVs are transcriptions rather than native exports: `rank` and `source_page` can be matched against positions in these images.

## Note

- The Results figure in a screenshot is the **live value at capture time**. S02's page oscillated between 575 and 574; the captured version is kept here, and the final count is recorded as 574.
- Screenshots change no CSV or log number; they are evidence only.
