# Playwright Suite
**Owner:** QA + Engineering

## Purpose
Browser automation, including the suite that verified the frozen LC-1 prototype — 37 screens and 304 interactive elements, click-tested with zero runtime errors.

## Methodology inherited from LC-1
The LC-1 verification used actual DOM instrumentation rather than memory-based review. That standard carries forward: assertions read the live DOM, they do not assume what the code should have produced.

## Known artifact — read before filing a bug
The Material Symbols icon font does not load in headless Chromium. Icons render as their literal ligature text (`arrow_upward` appears as 155px of text), producing overflow and sizing failures that **do not occur in a real browser.**

Two consequences:
1. Confirm any layout failure in a real browser before treating it as real.
2. All text assertions must be case-insensitive — `text-transform: uppercase` on header labels otherwise causes false negatives.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
