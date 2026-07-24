# Auth Service
**Owner:** Engineering · **Store:** PostgreSQL · **Status:** Not started

## Purpose
Identity, sessions, and — critically — consent records.

## Responsibilities
- Registration, login, session management
- Token issuance and rotation
- **Consent records:** who may access whose health data, and when that was granted or revoked

## Constraints
- Consent writes must be transactional. This is the main reason PostgreSQL is in the stack — see [ADR-002](../../docs/product/decision-log/ADR-002-dual-datastore.md).
- Consent history is append-only and immutable. Revocation is a new record, never a deletion.
- Handling of minor users is **BLOCKED** pending legal review (citation tracker item 5.8). Do not build signup without resolving it.

## Not this service's job
Authorization decisions inside other services. Auth issues the claim; each service enforces it.

## Related
- [`services/README.md`](../README.md)
- [`docs/engineering/architecture/system-architecture.md`](../../docs/engineering/architecture/system-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
