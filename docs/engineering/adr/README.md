# Technical Architecture Decision Records
**Owner:** Engineering

## Purpose
Technical decisions, recorded the same way product decisions are.

## Relationship to the product decision log
[`docs/product/decision-log/`](../../product/decision-log) holds decisions with product or business consequences — the monorepo choice, the datastore split, licensing, safety-trigger placement. This folder holds purely technical ones: library selection, protocol choices, internal patterns.

When in doubt, put it in the product decision log. Over-recording costs a file; under-recording costs the reasoning.

## Format
Same as the product log: `ADR-<n>-<slug>.md`, with Context, Decision, Alternatives considered, Consequences, and a revisit trigger.

## Decisions likely needed first
| Decision | Why it matters |
|---|---|
| Modular monolith vs. eight services | Flagged in `services/README.md` as probably premature at current team size |
| Kubernetes vs. managed platform | Same over-engineering concern |
| Mobile stack | Blocks `apps/mobile/` entirely |
| Model provider selection | Blocked on data-retention terms — see threat model assumptions |

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
