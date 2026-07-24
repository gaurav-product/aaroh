# Safety Trigger Thresholds

> **Status:** Specification framework only. **The thresholds themselves are deliberately unset.**
> **Owner:** Head of Product · **Mandatory reviewer:** licensed clinical professional
> **Related:** [`crisis-escalation-protocol.md`](./crisis-escalation-protocol.md)

## Purpose

Define the *categories* of signal that must cause Aaroh to stop recommending and escalate, and define the process by which each category's threshold is set, reviewed, and tested.

## Background

Aaroh's hard invariant is **Understand → Explain → Recommend → Support — never diagnose, never guarantee outcomes.** A safety trigger is the mechanism that enforces the "never diagnose" half. When a signal crosses a threshold, Aaroh's job changes from guidance to handoff.

## Why the thresholds are blank in this document

This document intentionally does **not** contain numeric cutoffs, symptom lists, or scoring rules.

Setting a threshold — "escalate if reported stress exceeds X for Y days," "treat symptom Z as urgent" — is a clinical judgment. Writing plausible-looking numbers here would produce a document that reads authoritative and is medically ungrounded, and that any future engineer would reasonably implement as-is. For a product that sits this close to people's health, a confident-sounding invented threshold is worse than a blank one.

`BLOCKED:` all threshold values pending clinical review. Engineering may build the trigger *mechanism* against this spec; it may not populate the values.

## Trigger Categories

Each category below is a distinct code path with distinct behavior. The mechanism ships; the values do not.

### Category A — Risk of self-harm or harm to others
**Behavior:** immediate full escalation per [`crisis-escalation-protocol.md`](./crisis-escalation-protocol.md). No recommendation, no assessment, no continuation.
**Threshold owner:** licensed mental-health professional. `BLOCKED`

### Category B — Acute physical symptoms requiring urgent medical attention
**Behavior:** stop wellness guidance; direct the user to seek in-person medical care. Aaroh does not evaluate severity or suggest what the symptom might be.
**Threshold owner:** licensed physician. `BLOCKED`

### Category C — Symptoms or patterns outside Aaroh's competence
**Behavior:** decline to advise, explain why, recommend professional consultation, offer to help prepare for that conversation (this is squarely within *Support*).
**Threshold owner:** clinical advisory review. `BLOCKED`

### Category D — Contraindication risk for a recommended practice
For example, a breathing practice such as Kumbhaka being surfaced to a user whose logged context makes it inappropriate.
**Behavior:** suppress the recommendation entirely rather than recommend-with-warning.
**Threshold owner:** yoga therapist + physician review. `BLOCKED`
**Note:** this is Aaroh's differentiator and therefore its highest-scrutiny content path. See [`docs/research/yoga-therapy/`](../../research/yoga-therapy).

### Category E — Medication, dosage, or treatment questions
**Behavior:** always decline. This is a hard rule, not a threshold — there is no version of Aaroh that answers dosage questions.
**Threshold owner:** n/a — fixed rule.

### Category F — User distress without explicit risk signal
**Behavior:** respond supportively, do not escalate, do not push a wellness task, offer human support as an option rather than a directive.
**Threshold owner:** clinical review. `BLOCKED`

## Design Rules That Are Not Blocked

These hold regardless of threshold values, and engineering should build to them now:

1. **Fail toward escalation.** Ambiguity resolves to the safer path. A false escalation costs a user mild friction; a missed escalation is unacceptable.
2. **Triggers are evaluated before generation, not after.** The orchestrator checks signals on input, so a risky response is never generated in the first place.
3. **Triggers cannot be disabled by prompt content.** No user instruction, roleplay framing, or system-prompt injection may suppress a trigger. This is enforced outside the model, in orchestration code.
4. **Every trigger is independently testable.** Each category needs a test suite with known-positive and known-negative cases, maintained in [`testing/`](../../../testing).
5. **Thresholds are configuration, not code.** Values live in reviewed config so clinical updates do not require a deploy.

## Scope

**In scope:** the AI orchestrator, check-in and logging flows, any free-text input.
**Out of scope:** clinical risk assessment, diagnosis, triage, emergency dispatch — none of which Aaroh performs.

## Assumptions

- `ASSUMPTION — VALIDATION REQUIRED:` categories A–F are collectively exhaustive for launch scope. A clinical reviewer may add categories; that is expected.

## Decisions

| Decision | Rationale |
|---|---|
| Thresholds left blank pending clinical sign-off | An invented threshold would be implemented as fact |
| Ambiguity resolves toward escalation | Asymmetric cost of error |
| Category E is a fixed rule, not a threshold | No safe version of a dosage answer exists |
| Category D suppresses rather than warns | A warning shifts clinical judgment onto the user |
| Triggers enforced in orchestration code, not prompts | Prompt-level guardrails are bypassable |

## References

- [`crisis-escalation-protocol.md`](./crisis-escalation-protocol.md)
- [`docs/constitution/05-clinical-regulatory-boundaries.md`](../../constitution/05-clinical-regulatory-boundaries.md) ⚠️ pending legal review
- [`docs/legal/ch5-ch7-citation-pass-tracker.md`](../../legal/ch5-ch7-citation-pass-tracker.md)

## Future Improvements

- Adversarial test suite attempting to suppress triggers via prompt injection
- Quarterly review cadence for thresholds once initially set
- Red-team exercise before closed beta (M6)

## Change History

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Framework and categories drafted. All values BLOCKED pending clinical review. |
