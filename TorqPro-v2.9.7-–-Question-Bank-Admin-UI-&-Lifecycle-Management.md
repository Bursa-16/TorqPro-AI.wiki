# TorqPro v2.9.7 – Question Bank Admin UI & Lifecycle Management

## Release Summary

Faz 2.9.7 introduces the Question Bank Administration interface and lifecycle management workflows for TorqPro.

## Main Improvements

- New Question Bank Admin UI
- Question list, search and filtering
- Question detail view
- Create and edit workflows
- Lifecycle actions:
  - Submit for review
  - Validate
  - Reject
  - Deprecate
  - Archive
  - Restore
  - Delete
- Validation status history
- Audit trail visibility
- Role-based administrative actions
- Full TR/EN interface support

## Backend Integration

An optional `include_status` parameter was added to the Question Bank retrieval API.

- Default value: `False`
- Existing API behavior remains unchanged
- Validation status can be retrieved efficiently without N+1 API calls

## Validation

| Item | Result |
|---|---|
| Full pytest suite | 2832 passed |
| Faz 2.9.7 backend tests | 13 passed |
| Faz 2.9.7 frontend tests | 30 passed |
| EN/TR Question Bank i18n parity | 115 / 115 |
| JavaScript syntax validation | PASS |
| flake8 validation | PASS |

## Release Information

- Version: v2.9.7
- Release date: 08 August 2026
- Status: Stable
- Main focus: Question Bank Admin UI & Lifecycle Management

## Release Assets

- `TorqPro_Faz_2.9.7_QUESTION_BANK_ADMIN_UI.bundle`
- `0001-feat-question-bank-add-admin-ui-and-lifecycle-management.patch`
- `SHA256SUMS_9.txt`
