# Wellness Content Library
**Owner:** Content + Clinical Advisor · **Status:** ⚠️ Migration pending

## Purpose
The 48-action content library — the reviewed content from which the AI orchestrator draws recommendations.

## Why this folder matters architecturally
The orchestrator **explains** content from this library; it does not originate clinical claims. That means this library, not the model, is where Aaroh's health information actually comes from. Its quality is the product's quality.

## Required fields per entry
| Field | Requirement |
|---|---|
| Action and description | |
| Evidence tier | Defensible per source, never applied by category |
| **Citation** | Primary source, or explicit `ASSUMPTION — VALIDATION REQUIRED` |
| **Contraindications** | **Mandatory, not optional.** Feeds safety trigger Category D, which suppresses rather than warns. |
| Population applicability | A finding in trained practitioners does not transfer to novice users |
| Version and review date | |

## Blockers before publishing to a public repository
Every efficacy claim here becomes a **public** claim. Route through the [citation tracker](../../docs/legal/ch5-ch7-citation-pass-tracker.md) — items 5.5 (yoga therapy) and 5.6 (Ayurveda) — before migration.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
