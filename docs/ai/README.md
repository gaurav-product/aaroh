# AI
**Owner:** AI · **Parent:** [`docs/`](../README.md)

## Purpose
How Aaroh's AI layer behaves, what constrains it, and how it is evaluated.

## Read this first
[`safety/safety-trigger-thresholds.md`](./safety/safety-trigger-thresholds.md) and [`safety/crisis-escalation-protocol.md`](./safety/crisis-escalation-protocol.md). Nothing else in this folder matters if those are not understood.

## Contents
| Path | Contents |
|---|---|
| [`safety/`](./safety) | Trigger categories and crisis escalation. **Highest-scrutiny documents in the repository.** |
| [`model-cards/`](./model-cards) | Per-model documentation, including exactly what data leaves Aaroh in a prompt |
| [`prompt-library/`](./prompt-library) | Versioned prompts. Prompts are reviewed artifacts, not configuration. |
| [`evaluation/`](./evaluation) | Eval suites, including adversarial tests for trigger suppression |

## Non-negotiables
1. The AI **explains and coordinates**. It does not originate clinical claims - those come from the reviewed content library.
2. Safety triggers are enforced in orchestration code, never in prompts. See [`ADR-005`](../product/decision-log/ADR-005-safety-triggers-outside-model.md).
3. Crisis resources are static content. The model is architecturally prevented from generating a helpline number.
4. Every prompt change needs an eval run. A prompt is code.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
