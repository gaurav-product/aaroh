# PostgreSQL Migrations
**Owner:** Engineering

## Purpose
Versioned, forward-only schema changes for the relational store.

## Conventions
- Filename: `<timestamp>_<description>.sql`
- Every migration is reversible, or documents explicitly why it is not
- Migrations run in CI against a throwaway database before they touch staging

## Tables expected here (M4)
| Table | Notes |
|---|---|
| `users` | Tier 2 |
| `sessions` | Tier 2 |
| `consents` | **Append-only.** Tier 2. Revocation is a new row. |
| `practitioners` | Credential records, citation tracker item 5.10 |
| `bookings` | |
| `subscriptions` | 🔒 Gated on M3 |

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
