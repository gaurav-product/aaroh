# ADR-004: Source-available license, not open source

**Status:** Accepted · **Date:** 2026-07-24 · **Decider:** Head of Product

## Context
The repository is public. A public repository invites the assumption that its code is freely reusable. Aaroh's code includes crisis-escalation logic and safety-trigger enforcement.

## Decision
A proprietary source-available license. Code is readable and contributable; clinical and safety logic in `services/ai-orchestrator/`, `services/health-engine/`, `docs/ai/safety/`, and `content/crisis-resources/` may not be redistributed.

## Alternatives considered
- **MIT or Apache 2.0.** Rejected: permissive licensing of crisis-escalation code means someone can fork it into a product with no clinical review, no verification cadence on helpline numbers, and no safety testing. The code's safety properties come from the process around it, and a license cannot transfer that process.
- **Fully closed / private repo.** Rejected because the founder chose public visibility. Note this trades away some protection.

## Consequences
**Positive:** safety-critical logic cannot be trivially redeployed without review; contribution remains possible.

**Negative:** not open source, so no OSI-community contribution dynamics. Recruiters and engineers reading the repo see a proprietary license, which may reduce goodwill relative to MIT.

**Carve-out path:** non-clinical components (design system, generic UI) may be re-licensed permissively via a future ADR.

## References
- [`LICENSE`](../../../LICENSE)

## Change History
| Version | Date | Change |
|---|---|---|
| v1.0 | 2026-07-24 | Accepted |
