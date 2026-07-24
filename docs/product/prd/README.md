# Product Requirements Documents
**Owner:** Product

## Purpose
One PRD per feature. Naming: `PRD-<feature-slug>.md`.

## Required before implementation
Every PRD must complete two sections before any code is written:
- **Constitutional alignment** — which step of Understand → Explain → Recommend → Support does this serve, and does it avoid diagnosing or guaranteeing outcomes?
- **Regulatory check** — does it touch pricing, clinical claims, or the practitioner network?

If either is unclear, the feature is not ready for a PRD.

Use [the template](../templates/PRD-template.md).

## Index
No PRDs written yet. First candidates, in dependency order: onboarding and consent, check-in and logging, Healing Score display, Ask-Aaroh conversational surface.

Note that the conversational surface should **not** be first, despite being the most exciting — it depends on safety triggers, which are `BLOCKED` on clinical review.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
