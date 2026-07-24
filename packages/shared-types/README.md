# Shared Types
**Owner:** Engineering · **Status:** Not started

## Purpose
Type definitions shared between clients and services, so an API contract change breaks the build rather than production.

## Requirement
Every type representing user data carries its data-classification tier as an annotation. This is what makes automated CI enforcement possible — see the future improvement noted in [`data-classification.md`](../../docs/security-privacy/data-classification.md).

Example intent:
```ts
/** @tier 3 - Sensitive Health */
interface HealthLogEntry { ... }
```

A field without a tier annotation should fail lint.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
