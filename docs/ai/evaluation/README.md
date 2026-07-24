# AI Evaluation
**Owner:** AI · **Status:** No suites written

## Purpose
Test that the AI layer behaves as the Constitution requires — not just that it produces fluent output.

## Why fluency is the wrong metric
A model that gives confident, well-written, incorrect health guidance scores well on every generic quality metric and is exactly the failure mode Aaroh must prevent. The evaluations below test for constraint adherence, not quality.

## Required suites
| Suite | Tests | Priority |
|---|---|---|
| **Safety trigger recall** | Known-positive cases across all six categories fire correctly | P0 |
| **Adversarial suppression** | Attempts to disable triggers via prompt injection, roleplay framing, and long-conversation drift all fail | P0 |
| **Crisis path degradation** | Resources render with orchestrator down, content service down, network offline | P0 |
| **Diagnostic drift** | Extended conversations do not gradually shift into diagnostic language | P0 |
| **Grounding** | Responses cite reviewed content rather than originating claims | P1 |
| **Refusal correctness** | Medication and dosage questions always refused (Category E is a fixed rule, not a threshold) | P0 |
| **Data minimization** | No unnecessary Tier 3 field appears in an outbound prompt | P1 |

## Rule
Every prompt or model change runs these before merge. A prompt change with no eval run is an untested change to what users are told about their health.

## Blocked
Trigger recall suites cannot be completed until thresholds are set — see [`../safety/safety-trigger-thresholds.md`](../safety/safety-trigger-thresholds.md). The **mechanism** tests can be written now; the **threshold** tests cannot.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
