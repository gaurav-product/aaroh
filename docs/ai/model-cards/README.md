# Model Cards
**Owner:** AI · **Status:** None written — no model selected

## Purpose
Document every model Aaroh uses, and — the section that matters most here — **exactly what data leaves Aaroh in a prompt.**

## Required per model card
| Section | Requirement |
|---|---|
| Model and version | Pinned. A floating model version is an unreviewed dependency change. |
| Provider and retention terms | `BLOCKED` until confirmed contractually that prompt content is not retained for training |
| **Data sent** | Field-by-field, with data classification tier. This is the privacy-critical section. |
| Minimization applied | What Tier 3 fields are stripped before the call |
| Known failure modes | Especially: confident wrong health guidance, drift toward diagnostic language |
| Evaluation results | Link to `docs/ai/evaluation/` |
| Fallback behaviour | What happens when this model is unavailable |

## Standing constraint
No Tier 3 health data enters a prompt until the provider's retention terms are confirmed in writing. This is listed as an unvalidated assumption in the [threat model](../../security-privacy/threat-model.md) and must be resolved, not inherited.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
