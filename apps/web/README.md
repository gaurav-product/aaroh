# Web Application
**Owner:** Engineering + Design · **Stack:** React · **Status:** Not started

## Purpose
The primary end-user surface, implementing the 37 screens designed in the frozen LC-1 prototype.

## Relationship to LC-1
LC-1 is a **frozen** single-file HTML prototype with an inlined design system and simulated data. This app implements those designs against real services. LC-1 is the reference; it is not the codebase and does not get edited.

There is currently a separate Lovable-hosted site (`welnova.lovable.app`). Decide deliberately whether this app replaces it, and record that as an ADR — two live web surfaces with different content is a trust problem for a health product.

## Requirements
- Design tokens from [`docs/design/design-system/`](../../docs/design/design-system) — bone / forest-green / gold, Source Serif 4 + Geist
- Crisis resources bundled client-side for offline fallback
- WCAG AA minimum contrast; the bone-on-gold combination is the known risk

## Testing note
The Playwright suite runs in headless Chromium where the Material Symbols icon font does not load, rendering ligatures as literal text (e.g. `arrow_upward` as 155px of text). This produces spurious overflow failures that are **not real-browser bugs**. Confirm any layout regression in a real browser. Text assertions must be case-insensitive due to `text-transform: uppercase` on header labels.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
