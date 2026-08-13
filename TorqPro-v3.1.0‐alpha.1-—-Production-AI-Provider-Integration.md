# v3.1.0-alpha.1

## Production AI Provider Integration

TorqPro v3.1.0-alpha.1 introduces the platform’s first production-oriented external AI provider integration while preserving deterministic engineering authority and the existing AI safety architecture.

## Release Status

* **Version:** `v3.1.0-alpha.1`
* **Stage:** Alpha / Pre-release
* **Stable Baseline:** `v3.0.0`
* **Validation:** `3395 passed, 13 skipped`
* **New Tests:** 24
* **Existing-Test Regressions:** 0

## What Was Added

### OpenAI Provider Integration

* Added `OpenAIModelClient`
* Added support for the OpenAI Responses API
* Added provider registration through the existing TorqPro AI provider registry
* Added environment-based API key and model configuration
* Added provider availability reporting

### Provider-Agnostic Transport Layer

A dedicated transport layer was introduced for external AI communication.

Key characteristics:

* direct `httpx` integration
* bounded request timeout
* bounded retry behavior
* retry only for transient failures
* safe handling of HTTP `429` and selected `5xx` responses
* no automatic provider fallback
* no engineering or calculation logic inside the transport layer

### Safety and Failure Handling

The provider integration preserves TorqPro’s existing engineering guarantees:

* deterministic engineering calculations remain authoritative
* AI output remains advisory
* AI cannot overwrite validated deterministic numeric results
* malformed or empty provider responses fail safely
* provider failures do not fabricate AI answers
* existing grounding and evidence-checking behavior remains unchanged
* existing audit and correlation-traceability architecture remains intact
* fail-closed behavior is preserved

## Configuration

The OpenAI provider is configured through environment variables:

```text
TORQPRO_OPENAI_API_KEY
TORQPRO_OPENAI_MODEL
TORQPRO_OPENAI_TIMEOUT_S
TORQPRO_OPENAI_MAX_RETRIES
```

Both the API key and model configuration are required for the OpenAI provider to be considered available.

No OpenAI model name is hardcoded as the TorqPro product default.

## Privacy and Audit

The integration was designed so that sensitive provider information is not intentionally persisted or exposed.

The implementation does not log or persist:

* API keys
* Authorization headers
* raw provider error bodies
* raw prompts through the new transport layer
* raw provider responses through the new transport layer

Existing safe audit metadata and traceability mechanisms remain available.

## Validation

Release validation completed successfully:

* Full test suite: **3395 passed, 13 skipped**
* AI test suite: **229 passed**
* New tests: **24**
* Existing-test regressions: **0**
* Dependency-direction tests: passed
* Safety/static guards: passed
* Numeric-literal safety guard: passed
* Flake8: clean
* `git diff --check`: clean
* Clean bundle-clone validation: passed
* Patch application validation: passed
* Release tree equivalence: confirmed

## Release Scope Boundaries

The following items are intentionally **not included** in v3.1.0-alpha.1:

* automatic provider fallback
* additional external AI providers
* default OpenAI wiring for `/api/ai/query`
* Joint Analysis AI expansion
* friction/lubrication AI expansion
* material-intelligence AI expansion
* new RBAC roles
* AI write or approval actions

These remain candidates for future phases.

## Known Limitation

No live OpenAI API request was executed during sandbox validation.

The integration was validated using mocked HTTP transport with zero external network calls. Live provider validation requires a deployment environment with valid OpenAI configuration and network access.

## Engineering Principle

> **Deterministic engineering calculations remain authoritative. AI is additive, explainable, traceable, and cannot override validated engineering results.**
