# TorqPro v2.9.9 – Question Bank Import / Export

## Release Summary

Faz 2.9.9 introduces JSON import and export capabilities for the TorqPro Question Bank.

## Main Improvements

- Question Bank JSON export
- Validated JSON import workflow
- Duplicate and conflict handling
- Created / skipped / rejected import reporting
- Import / Export controls in the Question Bank UI
- TR/EN language support
- Transaction-safe import processing

## API

- `GET /api/question-bank/export`
- `POST /api/question-bank/import`

## Validation

| Item | Result |
|------|--------|
| New Faz 2.9.9 tests | 47 passed |
| Full pytest suite | 2945 passed |
| Failed tests | 0 |
| Flake8 | Clean |
| VERSION | 2.9.9 |

## Release Assets

- `TorqPro_Faz_2.9.9_QUESTION_BANK_IMPORT_EXPORT.bundle`
- `0001-faz-2.9.9-question-bank-import-export.patch`
- `SHA256SUMS_2.9.9.txt`

## Release Information

- Version: `v2.9.9`
- Release date: 08 August 2026
- Status: Latest
- Main focus: Question Bank Import / Export

## Related Commit

- `f3bda3b` — `feat(question-bank): add Faz 2.9.9 import export workflow`