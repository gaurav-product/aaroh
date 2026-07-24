# MongoDB Schemas
**Owner:** Engineering

## Purpose
Document schemas for the flexible store. "Schemaless" does not mean undocumented — every collection's expected shape is defined here.

## Collections expected here (M4)
| Collection | Tier | Notes |
|---|---|---|
| `health_logs` | 3 | Append-only; server-side timestamps |
| `conversations` | 3 | AI conversation state |
| `wellness_map` | 3 | Includes confidence tiers |
| `content_library` | 0 | 48-action library; every entry carries a citation |
| `crisis_resources` | 0 | **Static, reviewed.** Never model-generated. |
| `escalation_events` | 4 | Timestamp and category **only** — never message content |

## Rule
Validation runs at the application boundary, not just in code paths. A flexible store makes it easy to write a malformed health record and discover it months later.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
