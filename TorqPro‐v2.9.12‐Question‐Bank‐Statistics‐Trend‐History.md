# TorqPro v2.9.12 – Question Bank Statistics Trend History

## Release Summary

Faz 2.9.12 introduces historical snapshot and trend support for the TorqPro Question Bank statistics infrastructure.

## Main Improvements

- Statistics snapshot persistence
- Historical statistics retrieval
- `POST /api/question-bank/stats/snapshot`
- `GET /api/question-bank/stats/history`
- Trend / History view in the Statistics panel
- Deterministic chronological history ordering
- TR/EN i18n parity preserved
- Existing `/api/question-bank/stats` contract preserved
- No charting library added
- No new dependency added

## Validation

| Item | Result |
|---|---|
| New Faz 2.9.12 tests | 49 |
| Full pytest suite | 3035 passed |
| Failed tests | 0 |
| Flake8 | Clean for Faz 2.9.12 changes |
| git diff --check | Clean |

## Release Assets

- TorqPro_Faz_2.9.12_QUESTION_BANK_STATISTICS_TREND_HISTORY.bundle
- 0001-feat-question-bank-add-Faz-2.9.12-statistics-trend-history.patch
- SHA256SUMS.txt

## Release Information

- Version: v2.9.12
- Release date: 08 August 2026
- Status: Latest
- Main focus: Question Bank Statistics Trend / Historical Snapshots

## Implementation Commit

- `8184efe` — feat(question-bank): add Faz 2.9.12 statistics trend history