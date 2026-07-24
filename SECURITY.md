# Security Policy

## Purpose
Aaroh handles personal health information. This document defines how vulnerabilities are reported and handled, separately from general bug reports, and separately from clinical-safety concerns (see below).

## Scope

This policy covers:
- Application security (`apps/`, `services/`)
- Infrastructure security (`infrastructure/`)
- Data handling and privacy (see also [`docs/security-privacy/threat-model.md`](./docs/security-privacy/threat-model.md))

This policy does **not** cover clinical-safety concerns (e.g., the AI orchestrator giving unsafe wellness guidance, or a crisis-escalation trigger failing to fire). Report those via the `clinical_content_review` issue template or, if urgent, directly to the project owner — see [`docs/ai/safety/crisis-escalation-protocol.md`](./docs/ai/safety/crisis-escalation-protocol.md).

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Instead:
1. Email the repository owner directly (contact listed in `docs/operations/onboarding.md`, restricted access) with a description, reproduction steps, and potential impact.
2. You will receive an acknowledgment within 3 business days.
3. We will work with you on a disclosure timeline once the issue is confirmed and a fix is in progress.

## Supported Versions

Aaroh is pre-alpha (`0.x`). During this phase, only the `main` branch receives security fixes — there is no LTS version yet.

| Version | Supported |
|---|---|
| `0.x` (main) | ✅ |
| Anything else | ❌ |

## Data Handling Principles

- **Privacy by design** is a constitutional principle (see [`docs/constitution/06-privacy-by-design.md`](./docs/constitution/06-privacy-by-design.md)), not a compliance afterthought.
- Health data is classified and handled per [`docs/security-privacy/data-classification.md`](./docs/security-privacy/data-classification.md).
- No health data leaves `services/` unencrypted, at rest or in transit.
- Secrets are never committed to this repository. Use the secrets manager referenced in `infrastructure/` — any secret found in a commit should be reported immediately and rotated.

## Security Review Requirements

- Any PR touching `services/auth-service/`, `services/payments-service/`, or database migrations requires a security-focused review, enforced via CODEOWNERS.
- Dependency vulnerabilities are scanned automatically in CI (`.github/workflows/security-scan.yml`).

## References
- [`docs/security-privacy/threat-model.md`](./docs/security-privacy/threat-model.md)
- [`docs/security-privacy/data-classification.md`](./docs/security-privacy/data-classification.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v1.0 | 2026-07-24 | Initial security policy published |
