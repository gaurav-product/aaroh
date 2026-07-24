# UI Components
**Owner:** Design + Engineering · **Status:** Not started

## Purpose
Implementation of the Aaroh design system as reusable components.

## Source of truth
[`docs/design/design-system/`](../../docs/design/design-system) holds the decisions. This package holds the code. Exact token values are extracted from the frozen LC-1 stylesheet — never restated from memory.

## Component rules
1. **No red for health states.** Red implies clinical alarm and a judgment Aaroh does not make. Concerning patterns use neutral or gold emphasis.
2. Composite scores are never displayed without their components visible.
3. Every interactive element meets minimum tap-target size.
4. Components accept no Tier 3 data they do not render — do not pass full health objects into presentational components.

## Possible open-source carve-out
This package is a candidate for permissive re-licensing, being non-clinical. See [ADR-004](../../docs/product/decision-log/ADR-004-source-available-license.md). Requires a new ADR to action.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
