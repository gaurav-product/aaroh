# North Star Metric

> **Owner:** Product · **Status:** Proposed, not ratified

## Purpose
Name the single metric Aaroh optimizes for, and state explicitly what it must not be.

## Background
The choice of north star metric is where health products most often go wrong. Engagement-based metrics - daily actives, session length, streaks - reward dependence. For a product whose stated goal includes encouraging collaboration with qualified professionals, a metric that rewards keeping users inside the app is directly opposed to the mission.

## Proposed metric
**Proportion of active users who took a coordinated health action** - completed a recommended practice, prepared for or attended a professional consultation, or shared a record with a practitioner - **in the trailing 30 days.**

This measures whether Aaroh caused something to happen in a person's actual health life, which is the *Support* step.

## Explicitly rejected metrics
| Metric | Why rejected |
|---|---|
| Daily active users | Rewards dependence, not benefit |
| Session length | Longer sessions may indicate confusion or unmet need |
| Check-in streak | Already over-weighted in the Healing Score; measures habit, not health |
| Healing Score improvement | Self-reported and gameable; optimizing it directly corrupts it |

## Assumptions
- `ASSUMPTION - VALIDATION REQUIRED:` "coordinated health action" is measurable without becoming invasive. Some components - did the user attend a consultation - may be unverifiable without surveillance the privacy principles forbid. Self-report may be the only acceptable instrument, with its accuracy limits accepted.

## Decisions
| Decision | Rationale |
|---|---|
| North star is an action metric, not engagement | A product that succeeds by being used more is not the same as one that succeeds by helping |
| Healing Score is not the north star | Optimizing a self-reported composite corrupts it |

## References
- [`healing-score-formula.md`](./healing-score-formula.md)

## Future Improvements
- Ratify or replace after M6 closed beta, when real behavioural data exists.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Proposed |
