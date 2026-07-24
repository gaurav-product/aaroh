# ADR-003: Razorpay as payment gateway

**Status:** Accepted (implementation gated) · **Date:** 2026-07-24 · **Decider:** Head of Product

## Context
Aaroh is India-first. Stripe onboarding for Indian entities carries limitations that made it impractical at Aaroh's stage.

## Decision
Razorpay as the payment gateway. **Implementation is gated:** `services/payments-service/` remains a stub interface, with the Razorpay integration behind a feature flag defaulting to off, until Chapter 7 rows clear the [citation pass tracker](../../legal/ch5-ch7-citation-pass-tracker.md).

## Alternatives considered
- **Stripe.** Rejected on India onboarding constraints.
- **Defer entirely.** Rejected: other services need a stable payment interface to build against, even unimplemented. Building the interface now and the implementation later separates the engineering dependency from the legal one.

## Consequences
**Positive:** India-native payment methods (UPI, netbanking); unblocks dependent services via a defined interface.

**Negative:** vendor lock-in to an India-centric provider complicates future international expansion. Razorpay becomes a Tier 2/3 data processor requiring vendor review.

**Note:** pricing itself (₹299/month, ₹2,499/year as previously scoped) is a Chapter 7 claim and is **not** cleared. Nothing about pricing ships until 7.1 clears.

## References
- [`docs/legal/ch5-ch7-citation-pass-tracker.md`](../../legal/ch5-ch7-citation-pass-tracker.md) - items 7.1, 7.5
- [`docs/operations/vendor-list.md`](../../operations/vendor-list.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v1.0 | 2026-07-24 | Accepted with implementation gate |
