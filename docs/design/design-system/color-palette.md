# Color Palette

> **Owner:** Design · **Source of truth:** LC-1 frozen prototype

## Purpose
Define Aaroh's colour tokens so web, mobile, and admin stay consistent.

## Palette
| Token | Role |
|---|---|
| Bone | Primary background; warm off-white, chosen over pure white to reduce clinical coldness |
| Forest green | Primary brand and action colour; signals growth and calm rather than medical urgency |
| Gold | Accent, used sparingly for emphasis and achievement |

Exact hex values are defined in the LC-1 prototype's inlined stylesheet and must be extracted verbatim during migration - see [`docs/MIGRATION.md`](../../MIGRATION.md). This file must not restate them from memory.

## Usage rules
1. **No red for health states.** Red reads as alarm and implies clinical judgment Aaroh does not make. Concerning patterns use neutral or gold emphasis, never alarm colouring.
2. **Gold is for emphasis, not reward.** Avoid gamification colouring around health behaviour.
3. **Contrast:** all text must meet WCAG AA minimum. Bone-on-gold combinations are the known risk and need checking.
4. Surfaces use glassmorphism per the LC-1 system; effects must not reduce text contrast below AA.

## Assumptions
- `ASSUMPTION - VALIDATION REQUIRED:` full palette contrast audit against WCAG AA has not been completed. Flagged in the LC-1 Design QA Report; needs re-verification in real browsers, since the prototype's Playwright runs had a known Material Symbols font-loading artifact that produced spurious layout readings.

## Decisions
| Decision | Rationale |
|---|---|
| Bone rather than white | Reduces clinical austerity |
| No red health states | Alarm colouring implies diagnosis |

## References
- [`typography.md`](./typography.md)
- [`docs/design/qa-reports/`](../qa-reports)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Documented from LC-1; hex extraction pending |
