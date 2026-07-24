# Vendor List
**Owner:** Operations · **Status:** Draft

## Purpose
Every third party that touches Aaroh data, and what they can see. This exists so the answer to "who has our users' health data" is one file, not an investigation.

## Vendors
| Vendor | Purpose | Data exposure | Status |
|---|---|---|---|
| Razorpay | Payment processing | Tier 2 personal + payment | 🔒 Not integrated; gated on M3. Chose over Stripe due to India onboarding — [ADR-003](../product/decision-log/ADR-003-razorpay.md) |
| Model provider | AI generation | **Potentially Tier 3** after minimization | ⚠️ Not selected. Retention terms unconfirmed. |
| Cloud hosting | Infrastructure | All tiers at rest | Not selected. Region blocked on data residency. |
| Tele-MANAS | Crisis referral | **None** — Aaroh surfaces the number; no data is transmitted | Verified 2026-07-24 |

## Requirements before any vendor is engaged
1. Written confirmation of what data they retain and for how long
2. Data residency compatible with India requirements (item 5.9)
3. For the model provider specifically: **written confirmation that prompt content is not retained for training.** Listed as an unvalidated assumption in the [threat model](../security-privacy/threat-model.md); it must be resolved before any Tier 3 data enters a prompt.
4. Breach notification obligations
5. Documented in a privacy impact assessment

## Note on Tele-MANAS
Listed for completeness, but it is not a vendor in the data sense — Aaroh displays a public helpline number. No integration, no data transfer, no agreement. Keeping it that way is deliberate: it is the simplest possible crisis referral and therefore the least likely to break.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
