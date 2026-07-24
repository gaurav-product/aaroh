# Mobile Application
**Owner:** Engineering + Design · **Status:** ⚠️ Stack undecided — do not scaffold yet

## Purpose
Native mobile surface for end users.

## Decision required before any code
React Native versus native Android is an unmade decision with long-term consequences. Scaffolding either one now converts an open question into a sunk cost.

| Option | For | Against |
|---|---|---|
| React Native | Shares components and types with `apps/web`; one team | Health-data background sync and platform integrations are harder |
| Native Android | Better platform integration; India's market is Android-dominant | Second codebase, second skill set, no sharing with web |

Aaroh's market being India-first is a genuine argument for Android-native and against assuming cross-platform parity matters. Record the decision as an ADR before writing code.

## Requirements once decided
- Crisis resources bundled for offline access — non-negotiable on mobile, where connectivity is least reliable
- No Tier 3 data in notification previews
- Design tokens shared with web wherever the stack permits

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created — stack decision pending |
