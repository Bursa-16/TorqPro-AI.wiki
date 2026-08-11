# TorqPro v3.0.0-beta.1 — Torque Recommendation Engine

## Overview

TorqPro v3.0.0-beta.1 introduces the first production-oriented **Deterministic Torque Recommendation Engine**.

This release establishes a controlled engineering recommendation layer on top of TorqPro's existing deterministic joint-analysis and calculation infrastructure.

The fundamental design principle is:

> Engineering calculations remain deterministic. AI does not generate or override torque values.

---

## Release Information

| Item | Value |
|---|---|
| Version | v3.0.0-beta.1 |
| Stage | Beta |
| Status | Completed |
| Main Feature | Deterministic Torque Recommendation Engine |
| Release Commit | `89f8f5135629d0812a7aa3936e0057ab5a88a2b9` |
| Test Suite | 3243 passed |
| Beta.1 Tests | 37 passed |
| Next Phase | v3.0.0-beta.2 — Engineering Reasoning Engine |

---

# What's New

## 1. Deterministic Torque Recommendation Engine

Beta.1 introduces a dedicated recommendation workflow:

Engineering Inputs  
→ Deterministic Joint Analysis  
→ Engineering Validation  
→ Recommendation Candidate  
→ Applicability / Confidence Assessment  
→ Explainability  
→ Audit / Traceability

The recommendation engine reuses TorqPro's existing engineering calculation stack rather than introducing a separate AI-generated calculation path.

---

## 2. Deterministic Engineering Source

The recommendation engine uses the existing joint-analysis infrastructure as its engineering source of truth.

Primary integration point:

`backend/calculation_engine/joint_analysis.py::analyze_joint()`

Existing engineering calculations, validation logic, torque windows, readiness information, warnings, critical findings and formula traceability remain part of the deterministic calculation chain.

No independent AI torque calculation was introduced.

---

## 3. Fail-Closed Recommendation Logic

Beta.1 introduces explicit fail-closed behavior.

When the engineering analysis identifies critical findings:

- the raw calculated engineering result may remain available for traceability;
- `recommended_torque` is withheld;
- the result clearly indicates that a usable recommendation cannot be issued;
- warnings and limitations explain the reason.

This prevents an engineering calculation from automatically becoming an approved recommendation when validation conditions are not satisfied.

---

## 4. Deterministic Confidence Classification

Recommendation confidence is classified using deterministic engineering conditions.

Supported classifications:

- `HIGH`
- `MEDIUM`
- `LOW`
- `NOT_APPLICABLE`

Confidence is based on engineering completeness, readiness, supported data, assumptions, warnings and validation status.

No arbitrary AI-generated confidence percentage is used.

---

## 5. Engineering Explainability

Each recommendation can provide structured engineering context including:

- calculated result;
- recommended torque;
- applicable torque range where available;
- engineering assumptions;
- warnings;
- limitations;
- validation status;
- calculation references;
- confidence / applicability;
- traceability information.

Explainability is available without requiring an external AI provider.

---

## 6. AI Safety Boundary

The numerical torque recommendation is independent of the AI provider layer.

AI providers cannot:

- generate an independent torque value;
- replace deterministic calculations;
- modify the calculated torque;
- override engineering validation;
- convert a failed engineering result into an approved recommendation.

Provider availability therefore has no effect on the numerical recommendation.

Beta.1 regression tests verify identical deterministic recommendation behavior across provider states including enabled, unavailable, failing and unconfigured conditions.

---

## 7. Audit and Traceability

Torque recommendation events reuse TorqPro's existing `audit_log` infrastructure.

The recommendation trace can contain the information required to reconstruct the engineering decision, including:

- normalized request inputs;
- deterministic calculation outcome;
- recommendation status;
- confidence classification;
- warnings;
- critical findings;
- recommended or withheld state;
- request correlation information.

No separate torque-recommendation audit database was required.

---

## 8. API

Beta.1 introduces the authenticated endpoint:

`POST /api/ai/torque-recommendation`

The endpoint provides structured access to the deterministic Torque Recommendation Engine while preserving the existing TorqPro authentication and engineering boundaries.

`X-Request-ID` correlation is also supported for traceability.

---

## 9. Proprietary Engineering Data Protection

The beta.1 architecture preserves the separation between internal engineering knowledge and externally visible API output.

Proprietary or OEM-specific engineering rule names are not intended to be exposed through the new recommendation API.

Internal engineering sources remain behind the deterministic calculation and validation layers.

---

# Architecture

```text
                 TORQPRO BETA.1
                       │
                       ▼
              Engineering Inputs
                       │
                       ▼
          Deterministic Joint Analysis
                       │
                       ▼
             Engineering Validation
                       │
             ┌─────────┴─────────┐
             │                   │
          VALID              CRITICAL
             │                   │
             ▼                   ▼
       Recommendation       Recommendation
          Candidate            Withheld
             │
             ▼
     Confidence / Applicability
             │
             ▼
        Explainability
             │
             ▼
       Audit / Traceability
             │
             ▼
          API Response