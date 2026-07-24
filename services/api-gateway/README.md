# API Gateway
**Owner:** Engineering · **Store:** none · **Status:** Not started

## Purpose
Single entry point for all clients. Handles routing, auth token verification, and rate limiting.

## Responsibilities
- Route requests to internal services
- Verify auth tokens before forwarding
- Enforce per-user rate limits
- Terminate TLS

## Constraints
- Must never log request bodies; they may contain Tier 3 health data.
- Rate limits must not apply to the crisis path. A user in distress must never be throttled.

## Not this service's job
Business logic. The gateway routes and verifies; it does not decide.

## Related
- [`services/README.md`](../README.md)
- [`docs/engineering/architecture/system-architecture.md`](../../docs/engineering/architecture/system-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
