# Content Service
**Owner:** Engineering · **Store:** MongoDB · **Status:** Not started

## Purpose
The wellness content library and — critically — crisis resources.

## Responsibilities
- Serve the 48-action content library
- Serve crisis resources as **static, reviewed content**
- Track content versions and citations

## Constraints
- **Crisis resources are never model-generated.** They are read from reviewed files. A hallucinated helpline number is a catastrophic failure.
- Every content entry carries a citation or an `ASSUMPTION — VALIDATION REQUIRED` marker.
- Contraindications are mandatory fields, not optional notes — see safety trigger Category D.

## Not this service's job
Deciding what to recommend. Content service serves; the orchestrator selects.

## Related
- [`services/README.md`](../README.md)
- [`docs/engineering/architecture/system-architecture.md`](../../docs/engineering/architecture/system-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
