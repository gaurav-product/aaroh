# System Architecture

> **Owner:** Engineering · **Status:** Pre-implementation design · **Related:** [`docs/engineering/handbook/`](../handbook), [`ADR-002`](../../product/decision-log/ADR-002-dual-datastore.md)

## Purpose
Describe the intended production architecture before it is built, so implementation has a target and deviations are deliberate.

## Background
The LC-1 prototype simulates all backend behaviour client-side in a single self-contained HTML file: 37 screens, a client-side router, simulated data, and a live Claude integration in the Ask-Aaroh chat with scripted offline fallbacks. This document specifies making that real.

## Diagram
```mermaid
flowchart TB
    subgraph Clients
        WEB[apps/web - React]
        MOB[apps/mobile]
        ADM[apps/admin]
    end
    GW[services/api-gateway]
    subgraph Core
        AUTH[auth-service]
        HE[health-engine]
        AI[ai-orchestrator]
        PRAC[practitioner-service]
        CON[content-service]
        NOT[notification-service]
        PAY["payments-service (stub)"]
    end
    subgraph Stores
        PG[(PostgreSQL)]
        MG[(MongoDB)]
    end
    EXT[Model provider]
    WEB --> GW
    MOB --> GW
    ADM --> GW
    GW --> AUTH & HE & AI & PRAC & CON & NOT & PAY
    AUTH --> PG
    PRAC --> PG
    PAY --> PG
    HE --> PG
    HE --> MG
    AI --> MG
    CON --> MG
    AI -.minimized payload.-> EXT
```

## Services
| Service | Responsibility | Store |
|---|---|---|
| `api-gateway` | Routing, auth verification, rate limiting | none |
| `auth-service` | Identity, sessions, consent records | PostgreSQL |
| `health-engine` | Health logs, Healing Score, Wellness Map | PostgreSQL + MongoDB |
| `ai-orchestrator` | The Understand -> Explain -> Recommend -> Support loop, safety triggers | MongoDB |
| `practitioner-service` | Directory, credentials, booking | PostgreSQL |
| `content-service` | Wellness content library, crisis resources | MongoDB |
| `notification-service` | Reminders, non-crisis messaging | MongoDB |
| `payments-service` | Razorpay. **Stub interface only** until Ch.7 clears | PostgreSQL |

## Critical path: the AI orchestrator
The orchestrator is the highest-risk component. Its request flow is fixed:

1. **Receive** user input.
2. **Evaluate safety triggers** - in orchestration code, before any generation. See [`ADR-005`](../../product/decision-log/ADR-005-safety-triggers-outside-model.md).
3. **If triggered** - abandon the objective, execute [`crisis-escalation-protocol.md`](../../ai/safety/crisis-escalation-protocol.md), serve static resources from `content-service`. Stop.
4. **If not triggered** - minimize the payload (strip Tier 3 fields not required), retrieve grounding content from `content-service`, generate.
5. **Return** with provenance - the user can see which content grounded the response.

Steps 2 and 3 are non-negotiable and must not be reordered or made conditional on configuration.

## Cross-cutting requirements
- **Service-to-service auth:** mutual authentication, not network-location trust.
- **Logging:** shared redaction library; Tier 3 fields never logged, enforced by CI check.
- **Degraded mode:** every service defines behaviour when its dependencies are down. The crisis path must function with all services down.
- **Consent checks:** every read of another user's health data (practitioner access) verifies consent transactionally against PostgreSQL.

## Assumptions
- `ASSUMPTION - VALIDATION REQUIRED:` eight services is right for launch scale. For a team of one to three this is likely too many; consider starting as a modular monolith with these as internal modules and extracting later. **This is the most consequential open architecture question.**
- `BLOCKED:` model provider selection and data-retention terms - see threat model assumptions.

## Decisions
| Decision | Rationale |
|---|---|
| Gateway in front of all services | Single place for auth verification and rate limiting |
| Safety evaluation before generation | Unsafe output never produced; see ADR-005 |
| Payments isolated as a stub | Legal gate enforced structurally, not by discipline |
| Responses carry provenance | Supports Explain; user can see the grounding |

## References
- [`ADR-002`](../../product/decision-log/ADR-002-dual-datastore.md), [`ADR-005`](../../product/decision-log/ADR-005-safety-triggers-outside-model.md)
- [`docs/security-privacy/threat-model.md`](../../security-privacy/threat-model.md)

## Future Improvements
- Decide modular monolith vs microservices before writing service code
- Per-service sequence diagrams for the top five user journeys

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Initial pre-implementation architecture |
