# LC-1 — Frozen Launch Candidate
**Owner:** Design · **Status:** 🧊 Frozen — do not edit

## Purpose
The frozen design reference for Aaroh: a single self-contained HTML file with 37 screens and 304 interactive elements.

## What "frozen" means
LC-1 does not change. It is the reference implementation of the design language and screen inventory as of the freeze. Improvements go into new PRDs and the design system — **not** back into this file. A prototype that keeps changing stops being a reference.

## Technical characteristics
- Single self-contained HTML file, inlined compiled Tailwind, no CDN dependencies
- Client-side router (`go()`), simulated data
- Bone / forest-green / gold palette, Source Serif 4 + Geist, glassmorphism surfaces
- Live Claude integration in the Ask-Aaroh chat, with scripted offline fallbacks
- Verified via Playwright headless Chromium: every button click-tested, zero runtime errors

## Migration note
The HTML file itself is not yet in this repository. It is large; consider **Git LFS** before committing it, or history grows permanently.

## Screen scope
Covers preventive-health identity, ambient AI, My Health Story, Understanding You (cause-effect chains), Freedom Journey, Sexual Wellness, Care Circle, Wellness Store, Expert Booking, Trust Center, the Ayurveda pillar (Dinacharya/Ritucharya with evidence tiers), integrative care plan, AI Health Assessment across 10 categories, "Why We Recommended This" transparency, and a 30/60/90 roadmap.

## Note on commercial screens
Wellness Store and any pricing surfaces in LC-1 are **design explorations, not cleared product.** They remain sealed as stubs pending Chapter 7 review.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created; prototype file migration pending |
