TorqPro GitHub Wiki içeriğini v3.0.0-alpha.5 final release durumuna göre güncelle.

AMAÇ
Wiki'de mevcut tarihsel bilgileri koru; yalnızca current status, alpha.5 release bilgileri ve roadmap'i güncelle.

GÜNCEL DURUM
Version: v3.0.0-alpha.5
Status: Pre-release
Final release commit: d338d868f5326bc3f1a38625727d2f3520336d49
Feature commit: 36fafba88465a9ef63d63f52aed80e0f65283944
Tests: 3206 passed
AI tests: 149 passed
New alpha.5 tests: 48

ALPHA.5 BAŞLIĞI
TorqPro AI v3.0.0-alpha.5 — Persistent Audit, Explainability & Provider Abstraction

Wiki'ye kısa ve profesyonel şekilde ekle:

## v3.0.0-alpha.5 Highlights

- Persistent AI audit trail
- Provider abstraction based on AIModelClient
- Deterministic/offline provider support
- Safe explainability and traceability metadata
- Success and failure audit records
- SHA-256 prompt/response traceability
- Admin-only persistent audit access
- Provider discovery endpoint
- Cross-platform Windows/Linux dependency guard compatibility

## API Surface

POST /api/ai/query
GET /api/ai/providers
GET /api/ai/audit
GET /api/ai/audit/{audit_id}

Audit list/detail endpoints are admin-only.

## Security & Privacy

- Raw prompts are not persisted
- Raw responses are not persisted
- API keys, tokens, secrets and credentials are not stored
- Internal reasoning / chain-of-thought is not exposed or persisted
- Provider errors are persisted using safe error categories
- Deterministic engineering calculations remain authoritative

## Architecture

Provider abstraction must be described as an AIModelClient-based abstraction.

Do NOT state that real OpenAI, Claude or Ollama integrations are completed.
They remain deferred.

Persistent audit must be described as durable SQLite-backed audit storage with additive/idempotent migration behavior.

## Validation

- tests/ai: 149 passed
- Full pytest: 3206 passed
- New alpha.5 tests: 48
- Failed: 0
- Safety/dependency guards: passed
- Windows/Linux compatibility: passed

## Development Status

v3.0.0-alpha.1 — AI Architecture Foundation — Completed
v3.0.0-alpha.2 — Retrieval & Grounding — Completed
v3.0.0-alpha.3 — Safety, Validation & Explainability — Completed
v3.0.0-alpha.4 — HTTP Gateway Exposure — Completed
v3.0.0-alpha.5 — Persistent Audit, Explainability & Provider Abstraction — Completed
v3.0.0-beta.1 — Torque Recommendation Engine — NEXT
v3.0.0-beta.2 — Engineering Reasoning Engine — Planned
v3.0.0-rc.1 — Performance, Security & Documentation — Planned
v3.0.0 — Stable Release — Planned

## Next Phase

v3.0.0-beta.1 — Torque Recommendation Engine

Açıklama:
Controlled torque recommendation layer built on top of TorqPro's deterministic engineering engine, validation, traceability and AI Gateway safety boundaries.

ÖNEMLİ
- Alpha.4'ü Current olarak bırakma.
- Persistent Audit'i future/roadmap özelliği olarak bırakma; artık Completed.
- Torque Recommendation Engine'i completed gösterme.
- Engineering Reasoning Engine'i beta.1'e karıştırma.
- Gerçek external AI provider entegrasyonlarını completed gösterme.
- Mevcut tarihsel Wiki kayıtlarını silme.
- Gereksiz yeniden yazım yapma.

Sonuçta bana Wiki'ye yapıştırılabilecek final Markdown içeriğini ver.