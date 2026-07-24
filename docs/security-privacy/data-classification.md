# Data Classification

> **Owner:** Security · **Related:** [`threat-model.md`](./threat-model.md), [`SECURITY.md`](../../SECURITY.md)

## Purpose
Define tiers for every category of data Aaroh handles, and the controls each tier requires. Engineers should be able to look up any field and know how to treat it.

## Background
Aaroh's data is unusually sensitive: health logs, mood and stress records, sexual wellness content interactions, and practitioner consultation records. Treating all of it as one undifferentiated blob leads either to over-restriction that blocks product work, or under-protection of the most sensitive fields. Tiers solve that.

## Tiers

### Tier 0 - Public
Marketing copy, published documentation, the wellness content library.
**Controls:** none beyond integrity. Safe to log, cache, and CDN.

### Tier 1 - Internal
Aggregate anonymized metrics, non-identifying telemetry, error traces with PII stripped.
**Controls:** access limited to team; not exposed to clients.

### Tier 2 - Personal
Name, email, phone, device identifiers, auth tokens.
**Controls:** encrypted at rest and in transit; never in URL parameters or query strings; never in application logs; access audited.

### Tier 3 - Sensitive Health
Symptom logs, mood and stress records, sleep data, Healing Score inputs and outputs, Wellness Map contents, AI conversation history, practitioner consultation notes, sexual wellness interactions.
**Controls:** everything in Tier 2, plus:
- Never written to application logs under any circumstance, including error paths
- Never included in analytics events, even hashed
- Never sent to a third party without explicit per-purpose consent
- Access requires audited, time-limited authorization - no standing access, including for engineers
- Retention limits defined per field and enforced in code, not policy
- Excluded from crash reports and session replay entirely

### Tier 4 - Crisis Event
The fact that a crisis escalation fired, plus timestamp and trigger category.
**Controls:** the triggering message content is **never stored**. See [`docs/ai/safety/crisis-escalation-protocol.md`](../ai/safety/crisis-escalation-protocol.md). Tier 4 is deliberately the smallest dataset in the system.

## Rules that apply everywhere
1. Data defaults to the **highest** plausible tier until explicitly classified lower.
2. Any new field added to a schema must be classified in the same PR that adds it.
3. Deriving a Tier 3 value from Tier 2 inputs produces Tier 3 data. Classification propagates upward, never downward.
4. `BLOCKED:` retention periods per field require legal review under India's DPDP Act. See item 5.9 in the [citation tracker](../legal/ch5-ch7-citation-pass-tracker.md).

## Assumptions
- `ASSUMPTION - VALIDATION REQUIRED:` Tier 3 as scoped above matches DPDP Act definitions of sensitive personal data. Counsel must confirm.

## Decisions
| Decision | Rationale |
|---|---|
| Five tiers, not three | Health data and crisis events need controls distinct from ordinary PII |
| Crisis message content never stored | No retention policy is safer than any retention policy here |
| Classification propagates upward only | Prevents laundering sensitive data into a lower tier via derivation |
| Default to highest tier | Fails safe when someone forgets to classify |

## References
- [`threat-model.md`](./threat-model.md)
- [`docs/legal/ch5-ch7-citation-pass-tracker.md`](../legal/ch5-ch7-citation-pass-tracker.md)

## Future Improvements
- Machine-readable classification annotations in schema definitions so CI can enforce tier rules automatically.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Initial classification drafted |
