# TorqPro v3.0.0-alpha.4 – HTTP Gateway Exposure

## Overview

TorqPro AI v3.0.0-alpha.4 introduces the first public HTTP exposure layer for the AI architecture.

This phase completes the transition from the internal AI architecture to a controlled external interface while preserving all existing engineering constraints.

The deterministic engineering engine remains the single authoritative source for numerical calculations.

---

## Objectives

The objectives of this phase were:

- Introduce the first AI HTTP gateway layer.
- Preserve the existing deterministic calculation engine.
- Maintain retrieval and grounding safety rules.
- Preserve dependency-direction guarantees.
- Maintain fail-closed behaviour.
- Avoid introducing additional external dependencies.
- Preserve backward compatibility.

---

## Architectural Principles

The following architectural principles remain unchanged.

### Deterministic calculations

The following values are never generated authoritatively by AI:

- Torque
- Clamp load
- Preload
- Friction coefficient
- Yield point calculations

These values continue to be produced exclusively by the deterministic TorqPro engineering engine.

---

### Retrieval safety

The AI layer may only use approved engineering knowledge sources.

The following content is excluded:

- Deprecated content
- Rejected content
- Non-publishable content
- Unsupported sources

---

### Dependency direction

The dependency direction remains strictly one-way:

```text
HTTP Gateway
        │
        ▼
AI Gateway
        │
        ▼
Retrieval Layer
        │
        ▼
Engineering Domain
        │
        ▼
Calculation Engine
```

No engineering module is allowed to import the AI layer.

---

## Implemented components

### Added components

```text
backend/api/routes/ai_gateway.py
tests/ai/test_http_route.py
```

### Updated components

```text
backend/app.py
tests/ai/test_ai_disabled_noop.py
tests/ai/test_dependency_direction.py
tests/test_faz_2_8_20_stage4_washer_resolution_closure_api.py
```

---

## Verification

| Verification item | Result |
|-------------------|----------|
| tests/ai | PASS |
| Full pytest suite | PASS |
| flake8 | PASS |
| Dependency-direction tests | PASS |
| Retrieval safety tests | PASS |
| HTTP route tests | PASS |
| git diff --check | PASS |

---

## Release information

| Item | Value |
|------|------|
| Version | 3.0.0-alpha.4 |
| Feature commit | f3a9f28 |
| Release commit | 179c890 |
| Status | Pre-release |

---

## Release artefacts

```text
torqpro-v3.0.0-alpha.4-release.bundle
0001-torqpro-v3.0.0-alpha.4.patch
SHA256SUMS.txt
```

---

## Next phase

```text
v3.0.0-alpha.5
```

Planned focus areas:

- AI model provider abstraction
- Persistent audit storage
- Extended explainability
- Additional engineering tools
- Production hardening