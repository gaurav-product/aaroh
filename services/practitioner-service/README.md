# Practitioner Service
**Owner:** Engineering · **Store:** PostgreSQL · **Status:** Not started

## Purpose
Practitioner directory, credential records, and booking.

## Responsibilities
- Practitioner profiles and specialisms
- Credential verification records
- Consultation booking and scheduling

## Constraints
- Every read of a user's health data by a practitioner must verify consent transactionally against auth-service.
- Credentialing claims are a **regulatory** matter — citation tracker item 5.10.
- The eight practitioners who consented to product inclusion have **not** consented to publication in a public repository. See [`content/README.md`](../../content/README.md).

## Not this service's job
Clinical judgment, or any assessment of practitioner quality.

## Related
- [`services/README.md`](../README.md)
- [`docs/engineering/architecture/system-architecture.md`](../../docs/engineering/architecture/system-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
