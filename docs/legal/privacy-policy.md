# Privacy Policy
**Status:** 🚫 NOT DRAFTED — requires licensed counsel

## Why this file contains no policy
A privacy policy is a legally binding statement about data handling. Under India's DPDP Act it carries specific obligations. Drafting one without counsel risks stating commitments Aaroh does not meet — which is both a legal exposure and, more importantly, a breach of the trust the Constitution places first.

## Critical requirement
The policy must match [`docs/security-privacy/data-classification.md`](../security-privacy/data-classification.md) **exactly.** If the policy promises a retention or access property the system does not implement, the gap must be closed in the system — not smoothed over in the policy.

Draft the policy from the engineering documents, never the reverse.

## Inputs
- [`data-classification.md`](../security-privacy/data-classification.md) — five tiers, Tier 3 sensitive health, Tier 4 crisis events
- [`threat-model.md`](../security-privacy/threat-model.md) — including what data reaches external model providers
- Constitution Ch. 6, Privacy by Design (migration pending cross-check)
- Vendor list — Razorpay and the model provider are both processors

## Open items blocking a draft
- Retention periods per field (`BLOCKED`, item 5.9)
- Data residency requirements — likely India-resident, unconfirmed
- Model provider retention terms — unconfirmed contractually
- Minor-user handling (item 5.8)

## Change History
| Version | Date | Change |
|---|---|---|
| — | 2026-07-24 | Placeholder created. No counsel engaged. |
