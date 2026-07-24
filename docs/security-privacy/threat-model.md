# Threat Model

> **Owner:** Security · **Status:** Draft, pre-implementation · **Related:** [`data-classification.md`](./data-classification.md)

## Purpose
Identify what can go wrong in Aaroh before the code exists, so mitigations are designed in rather than retrofitted.

## Background
Aaroh is a health product handling Tier 3 data with an AI layer that talks directly to users about their health. That combination creates threat classes that a typical CRUD application does not have - notably, threats where the system behaves exactly as designed and still causes harm.

## Scope
All services in `services/`, all clients in `apps/`, the data stores in `database/`, and the AI orchestration path. Excludes third-party internals (Razorpay, model providers), which are covered by vendor review in `docs/operations/vendor-list.md`.

## Trust boundaries
| Boundary | Crossing | Risk |
|---|---|---|
| Client -> API gateway | User input, auth tokens | Untrusted input, token theft |
| Gateway -> services | Internal calls | Lateral movement if gateway compromised |
| Orchestrator -> model provider | Prompt content, potentially Tier 3 data | Data leaving Aaroh's control |
| Services -> Razorpay | Payment data | Third-party exposure |
| Practitioner -> user record | Consultation access | Over-broad access to health data |

## Threats (STRIDE)

### Spoofing
- Account takeover via credential stuffing. *Mitigation:* rate limiting, MFA before M6, no password-only auth for practitioner accounts.
- Practitioner impersonation. *Mitigation:* credential verification at onboarding; see citation tracker item 5.10.

### Tampering
- Modification of health logs to alter a Healing Score. *Mitigation:* append-only log with server-side timestamps; scores derived server-side only.
- **Prompt injection to disable safety triggers.** *Mitigation:* triggers evaluated in orchestration code outside the model, per [`safety-trigger-thresholds.md`](../ai/safety/safety-trigger-thresholds.md) rule 3. This is the highest-priority tampering threat in the system.

### Repudiation
- Disputed consent for practitioner access. *Mitigation:* immutable consent audit trail. Note this pushes toward relational storage for consent records - see `ADR-002`.

### Information Disclosure
- Tier 3 data in application logs. *Mitigation:* log redaction enforced in a shared library, tested in CI.
- Tier 3 data in analytics or crash reports. *Mitigation:* Tier 3 excluded at the SDK boundary, not filtered downstream.
- **Tier 3 data sent to a model provider.** *Mitigation:* explicit data-minimization pass before any prompt construction; document exactly what leaves in `docs/ai/model-cards/`.
- Enumeration of practitioner or user records. *Mitigation:* non-sequential identifiers, authorization checks per record.

### Denial of Service
- Orchestrator exhaustion via expensive generations. *Mitigation:* per-user quotas, degraded-mode static responses.
- **Crisis path unavailability.** *Mitigation:* static fallback resources bundled client-side. A user in crisis must never see an error page.

### Elevation of Privilege
- Admin console over-access to health records. *Mitigation:* Tier 3 requires audited, time-limited authorization; no standing engineer access.
- Service-to-service calls without authorization. *Mitigation:* mutual auth between services, not network-location trust.

## Threats unique to an AI health product
These do not appear in standard STRIDE and matter more here than most of the above.

| Threat | Description | Mitigation |
|---|---|---|
| Hallucinated crisis resource | Model invents a helpline number | Resources are static content, architecturally never generated |
| Confident wrong guidance | Model gives fluent, plausible, incorrect health information | Evidence-informed content library as the recommendation source; model explains, does not originate clinical claims |
| Silent scope creep into diagnosis | Model gradually behaves diagnostically over a long conversation | Trigger Category C; adversarial eval suite in `docs/ai/evaluation/` |
| Contraindicated practice surfaced | A breathing or yoga practice inappropriate for a user's context | Trigger Category D - suppress rather than warn |
| Over-reliance | User substitutes Aaroh for professional care | Product design surfaces professional consultation as the default, not the fallback |

## Assumptions
- `ASSUMPTION - VALIDATION REQUIRED:` model provider does not retain prompt content for training. Must be confirmed contractually before any Tier 3 data enters a prompt.

## Decisions
| Decision | Rationale |
|---|---|
| Safety triggers enforced outside the model | Prompt-level guardrails are bypassable by design |
| Crisis resources never model-generated | Removes an entire catastrophic failure class |
| No standing engineer access to Tier 3 | Convenience is not worth the exposure |
| AI-specific threats tracked separately from STRIDE | They are the threats most likely to actually harm a user |

## References
- [`data-classification.md`](./data-classification.md)
- [`docs/ai/safety/safety-trigger-thresholds.md`](../ai/safety/safety-trigger-thresholds.md)

## Future Improvements
- Per-service threat model as each service is implemented
- Red-team exercise before M6 closed beta
- Automated CI check for Tier 3 fields appearing in log statements

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Initial threat model drafted pre-implementation |
