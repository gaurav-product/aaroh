# Engineering Backlog
**Owner:** Engineering · **Status:** ⚠️ Migration pending

## Purpose
Prioritized engineering work.

## Migration required
An engineering backlog exists outside this repository, produced alongside the Engineering Handbook. Migrate it rather than rewriting.

## Sequencing note
The natural instinct is to build the AI conversational surface first — it is the most visible part of the product. That sequencing is wrong here. The orchestrator depends on safety triggers, and every trigger threshold is `BLOCKED` pending clinical review. Building it first means either waiting, or shipping a conversational health assistant with no functioning safety layer.

**Suggested order:**
1. Decide modular monolith vs. microservices (ADR) — before writing service code
2. Auth service with consent modelling (the hardest correctness problem, and everything else depends on it)
3. Health logging and Healing Score
4. Content service, including static crisis resources and their fallback path
5. AI orchestrator — only once thresholds are set

## Standing technical items
| Item | Priority |
|---|---|
| Shared log-redaction library, with CI enforcement | P0 |
| Crisis path degraded-mode tests | P0 |
| Data classification annotations in shared types | P1 |
| Split single-file Handbook into 21 documents | P2 |
| Git LFS for the LC-1 prototype HTML | P2 |

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created with standing items; full migration pending |
