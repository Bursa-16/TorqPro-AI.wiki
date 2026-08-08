# TorqPro v2.9.8 – Question Bank Bulk Lifecycle Operations

## Release Summary

Phase 2.9.8 introduces bulk lifecycle and bulk tag operations for the TorqPro Question Bank.

## Main Improvements

- Bulk lifecycle transition API
- Bulk tag add/remove API
- Multi-select Question Bank UI
- Select-all support
- Bulk action toolbar
- Partial-success result handling
- Double-submit protection
- TR/EN localization support

## API

- `POST /api/question-bank/questions/bulk/transition`
- `POST /api/question-bank/questions/bulk/tags`

## Validation

| Item | Result |
|------|--------|
| Faz 2.9.8 tests | 66 passed |
| Complete Question Bank suite | 352 passed |
| Full regression suite | 2898 passed |
| Failed tests | 0 |

## Release Information

- Version: v2.9.8
- Status: Stable
- Main focus: Question Bank Bulk Lifecycle Operations
- Merge PR: #44

## Related Commit

- `586bb70` — feat(question-bank): add bulk lifecycle and tag operations for Faz 2.9.8

## Release Assets

- `TorqPro_Faz_2.9.8_QUESTION_BANK_BULK_OPERATIONS.bundle`
- `0001-feat-question-bank-add-bulk-lifecycle-and-tag-operations-for-Faz-2.9.8.patch`
- `SHA256SUMS_Faz_2.9.8.txt`