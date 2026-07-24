# Healing Score Formula

> **Owner:** Product · **Status:** Specified, not clinically validated
> **Related:** [`north-star-metric.md`](./north-star-metric.md)

## Purpose
Document how the Healing Score is computed, and - more importantly - what it does and does not claim to mean.

## Background
The Healing Score is Aaroh's primary user-facing composite indicator. It exists to make patterns legible, which is the *Understand* step of the product loop.

## Formula
| Component | Weight |
|---|---|
| Stress trend | 40% |
| Sleep consistency | 35% |
| Check-in streak | 25% |

## What this score is not
This matters more than the arithmetic:

- **Not a health score.** It does not measure health. It measures three self-reported behavioural signals.
- **Not clinically validated.** `ASSUMPTION - VALIDATION REQUIRED:` the weights are a product judgment, not a clinically derived model. No published instrument was used to set 40/35/25.
- **Not comparable between users.** Two users with the same score are not in comparable health.
- **Not a target to optimize.** A rising score caused by check-in streak alone is not improvement.

## Design constraints
1. The score is always displayed with its components visible. A single number with no breakdown invites exactly the misreading above.
2. Copy accompanying the score must never imply diagnosis, prognosis, or guaranteed outcome. This is a Chapter 5 constraint.
3. Computed server-side only, from append-only logs - see `docs/security-privacy/threat-model.md` (Tampering).
4. Score inputs and outputs are Tier 3 Sensitive Health data.
5. A user with insufficient data sees no score, not a low score.

## Assumptions
- `ASSUMPTION - VALIDATION REQUIRED:` check-in streak belongs in a health-adjacent score at all. It measures engagement with Aaroh, which is a product metric, and its inclusion at 25% risks conflating "using the app" with "improving." This is the weighting most worth challenging in clinical review.

## Decisions
| Decision | Rationale |
|---|---|
| Components always shown alongside the composite | Prevents the number being read as a health verdict |
| No score below a data threshold | A misleading score is worse than no score |
| Server-side computation only | Integrity; prevents client tampering |

## References
- [`docs/legal/ch5-ch7-citation-pass-tracker.md`](../../legal/ch5-ch7-citation-pass-tracker.md)
- [`docs/constitution/README.md`](../../constitution/README.md)

## Future Improvements
- Clinical review of weights, and of whether check-in streak belongs at all
- Confidence indicator reflecting input data density

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Formula documented with explicit non-claims |
