# Unit Tests
**Owner:** Engineering

## Purpose
Fast, isolated tests for individual functions, components, and service modules.

## Conventions
- Python: `pytest`, run in CI via [`test.yml`](../../.github/workflows/test.yml)
- TypeScript: co-located component tests
- No network calls; no real database

## Required coverage
Coverage percentage targets are less useful than naming what must be covered:
- Healing Score computation, including the below-threshold case that must yield **no score**
- Consent grant and revocation logic
- Log redaction of Tier 3 fields
- Every safety trigger category's evaluation function

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
