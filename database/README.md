# Database
**Owner:** Engineering · **Status:** Not provisioned

## Purpose
Schemas, migrations, and seed data for both stores.

## Why two stores
See [ADR-002](../docs/product/decision-log/ADR-002-dual-datastore.md), which also records that this is the weakest decision in the log and the most worth revisiting.

| Store | Holds | Why |
|---|---|---|
| [`postgres/`](./postgres) | Auth, consent, practitioners, billing | Referential integrity and auditable history are legally load-bearing |
| [`mongodb/`](./mongodb) | Health logs, AI conversation state, content library | Schema-flexible, append-heavy |

## Rules
1. Every schema change ships as a migration. No manual production changes, ever.
2. Every new field is classified per [`data-classification.md`](../docs/security-privacy/data-classification.md) **in the same PR**.
3. Consent tables are append-only. Revocation writes a new row; it never deletes.
4. No cross-store transactions exist. Any operation spanning both needs explicit application-level consistency handling — design it, don't assume it.
5. Seed data contains **no real user data**, ever. Not anonymized real data — synthetic only.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
