# Kubernetes
**Owner:** DevOps

## Purpose
Orchestration manifests for staging and production.

## ⚠️ Scope warning
Kubernetes is here because the target architecture lists it, not because it is proven necessary. For a team of one to three at pre-launch scale, it is likely premature — the operational burden is substantial and the benefit only appears at scale Aaroh does not yet have.

Consider a simpler managed platform first, and record either choice as an ADR. This mirrors the modular-monolith question in [`services/README.md`](../../services/README.md); the same reasoning applies.

## Requirements if adopted
- Resource limits on every workload
- Liveness and readiness probes distinguishing "starting" from "broken"
- Secrets from a secrets manager, never from manifests
- The crisis path's static fallback must not depend on cluster health

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
