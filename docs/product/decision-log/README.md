# Product Decision Log (ADRs)

## Purpose
One file per decision that is costly or irreversible. The point is not to record that a decision happened, but to record *why*, so a future team can tell a deliberate choice from an accident.

## When to write one
Write an ADR if reversing the decision later would cost more than a week, if it constrains future architecture, or if a reasonable person could have chosen differently. Do not write one for routine choices.

## Naming
`ADR-<n>-<slug>.md`, zero-padded, never renumbered. Superseded ADRs stay in place with status updated - the history is the value.

## Status values
`Proposed` | `Accepted` | `Superseded by ADR-<n>` | `Rejected`

## Index
| # | Decision | Status |
|---|---|---|
| [001](./ADR-001-monorepo.md) | Monorepo over multiple repositories | Accepted |
| [002](./ADR-002-dual-datastore.md) | PostgreSQL and MongoDB together | Accepted |
| [003](./ADR-003-razorpay.md) | Razorpay as payment gateway | Accepted |
| [004](./ADR-004-source-available-license.md) | Source-available license, not open source | Accepted |
| [005](./ADR-005-safety-triggers-outside-model.md) | Safety triggers enforced outside the model | Accepted |

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Log created with ADRs 001-005 |
