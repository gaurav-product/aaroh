# ADR-005: Safety triggers enforced outside the model

**Status:** Accepted · **Date:** 2026-07-24 · **Decider:** Head of Product

## Context
Aaroh needs to stop and escalate when a user shows risk signals. The enforcement point could be the system prompt, or orchestration code around the model.

## Decision
Safety triggers are evaluated in orchestration code, on input, before generation. The system prompt reinforces them but is never the enforcement mechanism.

## Alternatives considered
- **System-prompt instructions alone.** Rejected: prompt-level guardrails are bypassable - by user framing, roleplay, injected content, or simple conversational drift over a long session. For a safety path, "usually holds" is not a specification.
- **Post-generation filtering.** Rejected: the unsafe response has already been produced, and any filter failure ships it. Checking input means the response is never generated.

## Consequences
**Positive:** triggers cannot be disabled by conversational content; independently unit-testable with known-positive and known-negative cases; auditable.

**Negative:** input-side classification will produce false positives, adding friction for some users. Accepted deliberately - trigger design fails toward escalation, per rule 1 of the threshold spec.

## References
- [`docs/ai/safety/safety-trigger-thresholds.md`](../../ai/safety/safety-trigger-thresholds.md)
- [`docs/security-privacy/threat-model.md`](../../security-privacy/threat-model.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v1.0 | 2026-07-24 | Accepted |
