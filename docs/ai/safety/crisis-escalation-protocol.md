# Crisis Escalation Protocol

> **Status:** Draft — requires clinical sign-off before any code implementing it ships.
> **Owner:** Head of Product, with mandatory review by a licensed mental-health professional.
> **Related:** [`safety-trigger-thresholds.md`](./safety-trigger-thresholds.md) · [`content/crisis-resources/`](../../../content/crisis-resources) · [`docs/constitution/03-product-philosophy.md`](../../constitution/03-product-philosophy.md)

## Purpose

Define exactly what Aaroh does when a user's input suggests they may be in crisis or at risk of harm. This is the single most consequential path in the product. It is specified here in advance, in writing, so that it is never improvised inside a prompt template or decided ad hoc during a sprint.

## Background

Aaroh's product philosophy is **Understand → Explain → Recommend → Support** — never diagnose, never guarantee outcomes. Crisis handling is the one place where that loop is deliberately interrupted. When risk signals appear, Aaroh stops trying to understand, explain, or recommend, and does exactly one thing: connects the person to human help.

This is not a degraded mode. It is the correct mode.

## Goals

- A user in distress reaches a human support pathway in the fewest possible steps
- Aaroh never attempts to assess, triage, or manage risk itself
- The protocol degrades safely — if the AI layer fails, static resources still render
- Every escalation is auditable without compromising user privacy

## Scope

**In scope:** the AI orchestrator's conversational surface, check-in flows, symptom/mood logging, and any free-text input field.

**Out of scope:** clinical risk assessment (Aaroh does not perform it), emergency dispatch (Aaroh does not contact services on a user's behalf), practitioner notification (deferred — see Open Questions).

## The Protocol

### Step 1 — Interrupt

On a triggered risk signal (see [`safety-trigger-thresholds.md`](./safety-trigger-thresholds.md)), the orchestrator immediately abandons the current conversational objective. It does not finish the previous recommendation, does not complete a wellness suggestion, and does not ask clarifying questions to "confirm" risk.

### Step 2 — Respond with care, not assessment

The response acknowledges what the person said, expresses that they deserve support, and surfaces the crisis resources. It must not:

- Ask the user to rate, quantify, or elaborate on their risk
- Offer a wellness practice, breathing exercise, or yoga intervention as a response to crisis
- Suggest the situation is manageable, temporary, or minor
- Continue any prior task

### Step 3 — Surface verified human resources

Render the resources from [`content/crisis-resources/india-helplines.md`](../../../content/crisis-resources/india-helplines.md) as static, non-AI-generated content. **These numbers are never produced by the model at inference time** — they are read from a reviewed file. A hallucinated helpline number is a catastrophic failure mode, so the model is architecturally prevented from generating one.

### Step 4 — Remain available, do not pursue

Aaroh stays open to conversation but does not push, does not follow up unprompted, and does not re-engage the wellness loop until the user clearly redirects.

### Step 5 — Log the event, minimally

Record that an escalation fired, with timestamp and trigger category only. **Do not log the user's message content.** See [`docs/security-privacy/data-classification.md`](../../security-privacy/data-classification.md).

## Fallback Behavior

| Failure | Required behavior |
|---|---|
| AI orchestrator unavailable | Static crisis resource panel still renders from local content |
| Content service unavailable | Hardcoded fallback resource block ships in the client bundle |
| Network offline | Client-side cached resource list displays |

There is no state in which a user showing risk signals sees nothing.

## Verified Crisis Resources (India)

Aaroh is India-first. Numbers below were verified against Government of India sources on 2026-07-24 and are mirrored in `content/crisis-resources/`.

| Service | Number | Notes |
|---|---|---|
| Tele-MANAS (National Tele Mental Health Programme, MoHFW) | **14416** or **1800-891-4416** | Free, 24×7, ~20 languages |

**Re-verification requirement:** helpline numbers change. This table must be re-verified quarterly, and the verification date updated. An out-of-date number in a crisis path is a P0 incident. This is tracked as a recurring operational task in [`docs/operations/`](../../operations).

`ASSUMPTION — VALIDATION REQUIRED:` the resource list should be expanded beyond Tele-MANAS before launch, and reviewed by a licensed professional for appropriateness and completeness. Aaroh should not ship with a single-entry crisis list.

## Assumptions

- Aaroh's initial market is India; international expansion requires a region-aware resource list before any non-India user is onboarded.
- Users may be minors. `BLOCKED:` handling of minor users in crisis requires separate legal and clinical review and is not specified here.

## Decisions

| Decision | Rationale |
|---|---|
| Crisis resources are static content, never model-generated | Eliminates the possibility of a hallucinated phone number |
| No risk quantification or triage by Aaroh | Aaroh is not a clinical system; assessing risk would cross the never-diagnose invariant |
| No wellness intervention offered in a crisis response | A breathing exercise is not an answer to risk, and offering one implies the situation is manageable by self-care |
| Message content is not logged on escalation | Privacy-by-design; the fact of escalation is enough for auditing |

## Open Questions

- Should a user's designated Care Circle contact ever be notified? `BLOCKED` — requires legal review of consent, and clinical review of whether notification helps or harms.
- Should escalation events surface to practitioners already in a user's care? `BLOCKED` — same review dependency.

## References

- Tele-MANAS, Ministry of Health & Family Welfare — https://telemanas.mohfw.gov.in/
- [`safety-trigger-thresholds.md`](./safety-trigger-thresholds.md)
- [`docs/constitution/03-product-philosophy.md`](../../constitution/03-product-philosophy.md)

## Future Improvements

- Region-aware resource resolution for non-India users
- Localized resource content in regional languages, matching Tele-MANAS's own language coverage
- Post-incident review template for every escalation that a user later reports as mishandled

## Change History

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Initial protocol drafted. Helpline verified against MoHFW sources. Not yet clinically reviewed. |
