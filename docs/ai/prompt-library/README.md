# Prompt Library
**Owner:** AI · **Status:** None written

## Purpose
Versioned prompts for every AI-driven surface.

## Core principle
**A prompt is code, not configuration.** It changes model behaviour in a health product. It gets version control, review, and tests — the same as any other code path that can affect what a user is told about their health.

## Rules
1. Every prompt change requires an evaluation run before merge. See [`../evaluation/`](../evaluation).
2. **Prompts never carry safety enforcement.** Triggers live in orchestration code — see [ADR-005](../../product/decision-log/ADR-005-safety-triggers-outside-model.md). A prompt saying "never diagnose" is a reinforcement, not a guarantee.
3. Every prompt states explicitly that the model explains reviewed content rather than originating clinical claims.
4. Prompts are versioned; a response's provenance records which prompt version produced it.

## Prompts expected
| Surface | Purpose |
|---|---|
| Ask-Aaroh chat | The main conversational surface |
| Health Story generation | Narrative synthesis from logged data |
| Pattern explanation | The *Explain* step |
| Consultation preparation | The *Support* step — helping a user prepare to talk to a professional |
| "Why we recommended this" | Transparency surface |

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
