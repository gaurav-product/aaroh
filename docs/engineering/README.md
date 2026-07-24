# Engineering
**Owner:** Engineering · **Parent:** [`docs/`](../README.md)

## Purpose
How Aaroh is built. Standards, architecture, and API contracts.

## Contents
| Path | Contents |
|---|---|
| [`handbook/`](./handbook) | The 21-document Engineering Handbook (migration pending - see [MIGRATION.md](../MIGRATION.md)) |
| [`architecture/`](./architecture) | [System architecture](./architecture/system-architecture.md), data flows |
| [`api-reference/`](./api-reference) | API contracts, generated from service definitions |
| [`adr/`](./adr) | Technical ADRs. Product-level decisions live in [`docs/product/decision-log/`](../product/decision-log) |

## Handbook conventions
The Handbook uses two markers that are load-bearing throughout this repository:
- **ASSUMPTION** - a reasonable default chosen where source documents are silent. Revisitable; never presented as fact.
- **BLOCKED** - a decision that cannot responsibly be made yet because it depends on clinical, legal, or willingness-to-pay validation. Surfaced, never guessed.

Commercial features are BLOCKED by design and exist only as interfaces.

## Before you write code
1. Read [`docs/ai/safety/`](../ai/safety) if touching the orchestrator.
2. Classify every new data field per [`data-classification.md`](../security-privacy/data-classification.md) in the same PR.
3. Check the [citation tracker](../legal/ch5-ch7-citation-pass-tracker.md) if touching pricing, clinical claims, or practitioners.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
