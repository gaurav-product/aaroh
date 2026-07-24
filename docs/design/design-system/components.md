# Components
**Owner:** Design · **Status:** Documented from LC-1; implementation pending

## Purpose
Component inventory and behavioural rules for the Aaroh design system.

## Source
The frozen LC-1 prototype contains 304 interactive elements across 37 screens with an inlined design system (glassmorphism surfaces, bone/forest-green/gold, Source Serif 4 + Geist). Component specifications are extracted from it — never restated from memory.

## Component rules that carry product meaning
These are not stylistic preferences; each encodes a constitutional constraint.

| Rule | Reason |
|---|---|
| Composite scores never render without their components visible | A single number invites reading as a health verdict — see [`healing-score-formula.md`](../../product/metrics/healing-score-formula.md) |
| No red for health states | Red implies clinical alarm and a judgment Aaroh does not make |
| Recommendation cards always show provenance | Supports *Explain*; the user can see what grounded the suggestion |
| Crisis resource panel renders without JavaScript state | It must survive orchestrator, network, and service failure |
| Practice cards surface contraindications inline, not behind a tap | A contraindication behind an interaction is a contraindication most users never see |
| No streak or gamification treatment on health behaviour | Rewards habit over health; see [`north-star-metric.md`](../../product/metrics/north-star-metric.md) |

## Inventory to document
Screen shell and navigation · Health Story narrative blocks · Wellness Map with confidence tiers · Healing Score display · Check-in inputs · Recommendation cards · Practice detail (with contraindications) · Practitioner cards · Consent dialogs · **Crisis resource panel** · Ask-Aaroh chat surface

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created; extraction from LC-1 pending |
