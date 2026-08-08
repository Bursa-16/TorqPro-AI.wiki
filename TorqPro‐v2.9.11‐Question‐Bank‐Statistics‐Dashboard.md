# TorqPro v2.9.11 – Question Bank Statistics Dashboard

## Release Summary

Faz 2.9.11 introduces a read-only Statistics / Coverage dashboard for the TorqPro Question Bank Admin UI.

## Main Improvements

- Added Question Bank Statistics / Coverage dashboard
- Reuses the existing `/api/question-bank/stats` endpoint
- Displays:
  - Total questions
  - Validation status distribution
  - Category distribution
  - Difficulty distribution
  - Question type distribution
- Added TR/EN i18n support
- Added loading, empty-state and API-error handling
- No backend business logic or persistence changes

## Validation

| Item | Result |
|---|---|
| New tests | 23 |
| Full pytest suite | 2986 passed |
| Failed tests | 0 |
| flake8 | Clean |
| git diff --check | Clean |

## Release Assets

- `TorqPro_Faz_2.9.11_QUESTION_BANK_STATISTICS_DASHBOARD.bundle`
- `0001-feat-question-bank-add-Faz-2.9.11-statistics-dashboard.patch`
- `SHA256SUMS.txt`

## Release Information

- Version: `v2.9.11`
- Release date: 08 August 2026
- Status: Released
- Main focus: Question Bank Statistics Dashboard
- Parent version: `v2.9.10`

## Related Commit

- `47fd3df0` — `feat(question-bank): add Faz 2.9.11 statistics dashboard`