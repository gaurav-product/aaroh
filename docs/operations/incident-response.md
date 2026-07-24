# Incident Response
**Owner:** Operations

## Purpose
What to do when something breaks, with severity defined by user harm rather than system state.

## Severity levels
| Level | Definition | Response |
|---|---|---|
| **P0** | Crisis path broken · health data exposed · unsafe guidance live · expired helpline number | Immediate. Drop everything. |
| **P1** | Core feature unavailable · auth or consent failure | Same day |
| **P2** | Partial degradation | Next business day |
| **P3** | Cosmetic | Normal backlog |

Note what counts as P0: **"unsafe guidance live" is a content problem, not an availability problem.** A fully operational system giving wrong health information is a more serious incident than an outage. Most incident frameworks miss this; a health product cannot.

An **expired verification date** on crisis resources is also P0 — treat it as a broken safety path, not stale documentation.

## P0 procedure
1. **Contain.** For unsafe content: pull it. For crisis path failures: confirm the static client-side fallback is serving.
2. **Assess exposure.** How many users, over what period, saw what.
3. **Communicate.** Affected users first. For health data exposure, DPDP Act breach notification obligations apply — involve counsel.
4. **Fix.**
5. **Postmortem within five working days.**

## Postmortem rules
- Blameless. The question is what made the failure possible, not who did it.
- Every postmortem produces at least one change to process, test coverage, or documentation.
- Postmortems for safety-path incidents are reviewed by whoever holds clinical review.

## What not to do
Do not resolve a crisis-path incident by disabling the trigger that fired. If a safety trigger is producing false positives, that is a threshold problem for clinical review — not an on-call decision. Triggers fail toward escalation by design.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
