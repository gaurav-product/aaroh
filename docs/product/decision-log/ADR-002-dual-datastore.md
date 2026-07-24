# ADR-002: PostgreSQL and MongoDB together

**Status:** Accepted · **Date:** 2026-07-24 · **Decider:** Head of Product

## Context
The Engineering Handbook's target stack specified MongoDB as the document store, following an Emergent-style React/FastAPI/MongoDB default. Aaroh's data, however, splits cleanly into two shapes with genuinely different requirements.

Consent records, practitioner credentials, and billing need referential integrity and an auditable trail. Health logs, AI conversation state, and the wellness content library are schema-flexible and append-heavy.

## Decision
Use both. PostgreSQL for relational and audit-critical data: auth, consent, practitioners, billing. MongoDB for flexible document data: health logs, AI conversation state, content library, Wellness Map.

## Alternatives considered
- **MongoDB only.** Rejected: consent audit trails are the one dataset where "eventually consistent" is not acceptable. If a user disputes practitioner access to their health record, the consent history must be transactionally correct. This is also a likely regulatory requirement under the DPDP Act.
- **PostgreSQL only** (JSONB for flexible data). Genuinely viable, and would reduce operational surface. Rejected primarily because it contradicts the existing Handbook without a strong enough win, and JSONB querying of deeply nested health-log shapes gets awkward. **This is the weakest decision in the log and the most worth revisiting.**

## Consequences
**Positive:** each dataset stored in the engine suited to it; transactional integrity where it legally matters.

**Negative:** two engines to operate, back up, and secure - real cost for a small team. No cross-store transactions, so any operation spanning both needs application-level consistency handling. Two sets of migration tooling.

**Revisit when:** operational burden becomes a bottleneck, or if consent modeling turns out simpler than expected.

## References
- [`docs/security-privacy/data-classification.md`](../../security-privacy/data-classification.md)
- [`docs/engineering/architecture/system-architecture.md`](../../engineering/architecture/system-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v1.0 | 2026-07-24 | Accepted |
