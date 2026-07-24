# Health Engine
**Owner:** Engineering · **Store:** PostgreSQL + MongoDB · **Status:** Not started

## Purpose
Health logs, the Healing Score, and the Wellness Map.

## Responsibilities
- Ingest check-ins, sleep, stress, and symptom logs
- Compute the Healing Score server-side
- Maintain the Wellness Map and its confidence tiers

## Constraints
- Score computed **server-side only**, from append-only logs. Never trust a client-supplied score.
- A user below the data threshold gets **no score**, not a low one.
- All inputs and outputs are Tier 3. See [`healing-score-formula.md`](../../docs/product/metrics/healing-score-formula.md), including its documented non-claims.

## Not this service's job
Interpretation. The engine computes; the orchestrator explains.

## Related
- [`services/README.md`](../README.md)
- [`docs/engineering/architecture/system-architecture.md`](../../docs/engineering/architecture/system-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
