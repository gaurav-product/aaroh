# Services
**Owner:** Engineering · **Stack:** FastAPI (Python) · **Status:** Not implemented (Milestone M4)

## Purpose
Backend microservices. Each is isolated so that `payments-service` can remain a stub while `health-engine` ships.

## ⚠️ Read this before creating any service
[`docs/engineering/architecture/system-architecture.md`](../docs/engineering/architecture/system-architecture.md) flags an unresolved question: **eight services is probably too many for a team of one to three.** A modular monolith with these as internal modules, extracted into services later when boundaries are proven, is very likely the better starting point.

Do not scaffold eight repositories-worth of service boilerplate before that decision is made. Record the decision as an ADR first.

## Services
| Service | Responsibility | Store | Status |
|---|---|---|---|
| [`api-gateway`](./api-gateway) | Routing, auth verification, rate limiting | — | Not started |
| [`auth-service`](./auth-service) | Identity, sessions, consent records | PostgreSQL | Not started |
| [`health-engine`](./health-engine) | Health logs, Healing Score, Wellness Map | PostgreSQL + MongoDB | Not started |
| [`ai-orchestrator`](./ai-orchestrator) | The product loop, safety triggers | MongoDB | Not started |
| [`practitioner-service`](./practitioner-service) | Directory, credentials, booking | PostgreSQL | Not started |
| [`content-service`](./content-service) | Content library, crisis resources | MongoDB | Not started |
| [`notification-service`](./notification-service) | Reminders, non-crisis messaging | MongoDB | Not started |
| [`payments-service`](./payments-service) | Razorpay — **stub interface only** | PostgreSQL | 🔒 Gated on M3 |

## Rules for every service
1. Classify every new data field per [`data-classification.md`](../docs/security-privacy/data-classification.md) in the same PR that adds it.
2. Service-to-service calls use mutual auth, never network-location trust.
3. Every service defines its degraded-mode behaviour. The crisis path must work with all services down.
4. Tier 3 health data never reaches application logs. Use the shared redaction library.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
