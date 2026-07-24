# AI Orchestrator
**Owner:** Engineering · **Store:** MongoDB · **Status:** Not started

## Purpose
The Understand → Explain → Recommend → Support loop. **The highest-risk component in the system.**

## Responsibilities
- Evaluate safety triggers on input, before any generation
- Execute crisis escalation when triggered
- Minimize payload before any external model call
- Generate grounded responses with visible provenance

## Constraints
**The request flow is fixed and must not be reordered:**
1. Receive input
2. Evaluate safety triggers — in orchestration code, never in a prompt ([ADR-005](../../docs/product/decision-log/ADR-005-safety-triggers-outside-model.md))
3. If triggered: abandon the objective, run the [crisis protocol](../../docs/ai/safety/crisis-escalation-protocol.md), stop
4. If not: minimize payload, retrieve grounding content, generate
5. Return with provenance

Steps 2 and 3 are non-negotiable and must never be made conditional on configuration.

## Not this service's job
Originating clinical claims. The orchestrator explains content from the reviewed library; it does not invent health information.

## Related
- [`services/README.md`](../README.md)
- [`docs/engineering/architecture/system-architecture.md`](../../docs/engineering/architecture/system-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
