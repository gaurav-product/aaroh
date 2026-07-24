# Design
**Owner:** Design · **Parent:** [`docs/`](../README.md)

## Purpose
Design decisions and their evidence. Distinct from [`design-assets/`](../../design-assets), which holds raw exported files - this folder holds the reasoning.

## Contents
| Path | Contents |
|---|---|
| [`design-system/`](./design-system) | [Colour](./design-system/color-palette.md), [typography](./design-system/typography.md), components |
| [`qa-reports/`](./qa-reports) | LC-1 Design QA Report (migration pending) |
| [`prototypes/`](./prototypes) | LC-1 frozen prototype - 37 screens, 304 interactive elements |

## LC-1 status
LC-1 is **frozen**. It is the design reference, not a living artifact. Changes go into new PRDs and the design system, not back into LC-1.

The QA report was produced through four review lenses - product designer, healthcare UX researcher, frontend engineer, clinical reviewer - using DOM instrumentation rather than memory-based review. That methodology is the standard for future QA passes.

## Known testing artifact
Headless Chromium does not load the Material Symbols icon font, rendering ligatures as literal text and producing spurious layout failures. Confirm any reported regression in a real browser first. Text assertions must be case-insensitive due to `text-transform: uppercase` on header labels.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
