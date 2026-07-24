# Payments Service
**Owner:** Engineering · **Store:** PostgreSQL · **Status:** 🔒 Stub only — gated on M3

## Purpose
Razorpay integration. **Interface only until Chapter 7 clears legal review.**

## Responsibilities
- Define the payment interface so dependent services can build against it
- Nothing else, yet

## Constraints
- The Razorpay implementation stays behind a feature flag **defaulting to off** until every Chapter 7 row in the [citation tracker](../../docs/legal/ch5-ch7-citation-pass-tracker.md) reads `CLEARED`.
- Pricing figures are themselves a Chapter 7 claim and are **not cleared**. Do not hardcode them.
- See [ADR-003](../../docs/product/decision-log/ADR-003-razorpay.md).

## Not this service's job
Going live. This service exists to be integrated against, not deployed.

## Related
- [`services/README.md`](../README.md)
- [`docs/engineering/architecture/system-architecture.md`](../../docs/engineering/architecture/system-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
