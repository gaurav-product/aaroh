# Typography

> **Owner:** Design · **Source of truth:** LC-1 frozen prototype

## Purpose
Define the type system shared across all Aaroh surfaces.

## Typefaces
| Face | Role |
|---|---|
| Source Serif 4 | Headings, editorial and narrative content - My Health Story, explanations |
| Geist | UI, body copy, data, labels |

The serif/sans pairing is deliberate: narrative health content reads as considered prose, while interface elements stay neutral. Explanations are where Aaroh does its most important work, so they get the more human typeface.

Exact scale, weights, and line heights come from the LC-1 stylesheet and must be extracted verbatim during migration rather than restated here.

## Rules
1. Explanatory and narrative content uses Source Serif 4. Never set a long explanation in UI sans.
2. Numeric data uses Geist with tabular figures where alignment matters.
3. Minimum body size must remain legible for older users - health products skew older than their designers assume.
4. `text-transform: uppercase` is used on some header labels. Note for QA: automated text assertions must be case-insensitive, or they produce false negatives.

## Known QA artifact
The LC-1 Playwright suite runs in headless Chromium where the Material Symbols icon font does not load, causing icon ligatures to render as literal words (for example `arrow_upward` as 155px of text). This produces spurious overflow and sizing failures that are **not real-browser bugs**. Any typography or layout regression reported by that suite must be confirmed in a real browser before being treated as real.

## Assumptions
- `ASSUMPTION - VALIDATION REQUIRED:` both typefaces' licences permit production web and mobile use at Aaroh's expected scale. Confirm before launch.

## Decisions
| Decision | Rationale |
|---|---|
| Serif for narrative, sans for UI | Explanations are the product's core value and warrant a human voice |

## References
- [`color-palette.md`](./color-palette.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Documented from LC-1; scale extraction pending |
