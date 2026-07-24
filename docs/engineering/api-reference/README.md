# API Reference
**Owner:** Engineering · **Status:** Not generated

## Purpose
The public and internal API contracts.

## Approach
Generate from FastAPI's OpenAPI output rather than hand-writing. Hand-written API docs drift from implementation within weeks, and a drifted contract in a health product means a client sending data the server interprets differently.

## Versioning
Versioned in the URL path (`/v1/...`). Deprecation notices carry for at least one full minor cycle before removal.

## Documentation requirements per endpoint
- Data classification tier of every request and response field
- Whether the endpoint can return Tier 3 data, and what consent it requires
- Degraded-mode behaviour
- Rate limits — and explicitly, whether the endpoint is exempt (the crisis path is)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
