# Source and field notes

## Source

- Chinese Test Dates in 2027: https://admin.chinesetest.cn/gonewcontent.do?id=51619013
- Related HSK Exam Guide date page: https://hsktestguide.com/hsk-test-dates-2027/

This repository transcribes the 2027 HSK/HSK Speaking calendar rows shown on the official source page: 11 dates for HSK Levels 1–6 plus HSK Speaking Test, and 2 dates for HSK Levels 7–9. Calendar dates are normalized to ISO 8601 (YYYY-MM-DD). The source's day-of-week labels are omitted.

## CSV fields

- `calendar_id`: the scheduled test date, used as a stable row key.
- `exam_group`, `levels`, `test_form`: the exam grouping and form stated by the calendar.
- `registration_deadline_pbt`, `registration_deadline_ibt_at_center`: registration deadlines shown for those forms. Blank means the calendar table has no value for that form.
- `result_release_pbt_hsk`, `result_release_ibt_at_center_hsk`, `result_release_hsk_speaking`: the release dates in the corresponding result columns.
- `festival_delay_fields`: names of date columns marked with ※ in the official calendar. The official note says result release dates marked ※ are delayed due to festival vacation. This file preserves the marker and does not infer the delay duration or calculate a replacement date.
- `official_calendar_url`: source URL for the row.

## Scope and limits

This is a transcription, not a live availability feed. A listed date does not guarantee a level, form, appointment, or seat at an individual test center. Check the current test-center listing before paying or making travel plans. The calendar does not specify which HSK version an individual center will offer.

The official page may be updated. If it changes, compare the source and update the affected CSV rows and this note with a dated commit. Do not infer missing values.

## Reuse

The CSV and this source note are offered under the [CC0 1.0 Universal dedication](https://creativecommons.org/publicdomain/zero/1.0/). The source page, its wording, marks, and any logos remain attributable to their respective owners. This repository is independent and is not affiliated with CTI.
