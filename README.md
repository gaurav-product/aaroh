<div align="center">

# Aaroh

### AI-Powered Personal Health Operating System

[![Status](https://img.shields.io/badge/status-pre--alpha-orange)](./ROADMAP.md)
[![Constitution](https://img.shields.io/badge/constitution-v1.0-forestgreen)](./docs/constitution)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](./LICENSE)
[![Regulatory Review](https://img.shields.io/badge/Ch.5%20%26%20Ch.7-pending%20legal%20review-red)](./docs/legal/ch5-ch7-citation-pass-tracker.md)
[![Docs](https://img.shields.io/badge/docs-in--progress-blue)](./docs)

**[Constitution](./docs/constitution/00-north-star.md)** · **[Engineering Handbook](./docs/engineering/handbook)** · **[Roadmap](./ROADMAP.md)** · **[Contributing](./CONTRIBUTING.md)** · **[Security](./SECURITY.md)**

</div>

---

## ⚠️ Important Disclaimer

**Aaroh is not a diagnostic tool, and it does not practice medicine.** Aaroh helps people understand, track, and prepare for conversations about their own health, and coordinates with qualified healthcare professionals — it never diagnoses, prescribes, or guarantees outcomes. This principle is a hard invariant of the product, defined formally in [`docs/constitution/03-product-philosophy.md`](./docs/constitution/03-product-philosophy.md). If you are in a health emergency, contact local emergency services or use the crisis resources listed in [`content/crisis-resources/`](./content/crisis-resources).

## Purpose

This repository is the single source of truth for how Aaroh is designed, built, documented, and operated. It exists so that product decisions, engineering decisions, and clinical/regulatory decisions all trace back to one place — the [Aaroh Constitution](./docs/constitution) — rather than living in scattered docs, chats, or people's heads.

## Overview

Aaroh coordinates four things across a person's health journey, and does nothing else:

| Capability | What it means | What it explicitly is *not* |
|---|---|---|
| **Understand** | Helps a person make sense of their own health signals (sleep, stress, symptoms, patterns) | Not a diagnostic engine |
| **Explain** | Translates patterns into plain-language explanations, grounded in evidence | Not medical advice |
| **Recommend** | Suggests evidence-informed next steps — lifestyle, practices, or "talk to a professional about X" | Not a prescription |
| **Support** | Coordinates continuity — records, reminders, practitioner communication | Not a replacement for a clinician |

Aaroh's strongest differentiator is its integrative grounding in **yoga therapy and behavioral science**, sitting alongside conventional preventive health tracking — see [`docs/research/yoga-therapy`](./docs/research/yoga-therapy).

## Current Build Status

| Milestone | Status |
|---|---|
| M0 — Constitutional Foundation | ✅ Complete |
| M1 — LC-1 Prototype Freeze (37 screens, 304 interactive elements) | ✅ Complete |
| M2 — Engineering Handbook (21 documents) | ✅ Complete |
| M3 — Ch.5 & Ch.7 Legal Citation Pass | 🔲 Pending |
| M4 — Backend Foundation | 🟡 In progress |
| M5 — AI Orchestrator v1 | 🔲 Not started |
| M6 — Closed Beta | 🔲 Gated on M3, M4, M5 |
| M7 — Commercial Unlock (payments, practitioner network) | 🔒 Gated on M3 |
| M8 — Public Launch | 🔲 Gated on M7 |

See the full [Roadmap](./ROADMAP.md) for detail.

## Architecture

```mermaid
flowchart LR
    subgraph Client
        WEB[apps/web]
        MOBILE[apps/mobile]
        ADMIN[apps/admin]
    end

    subgraph Edge
        GW[services/api-gateway]
    end

    subgraph Core["Core Services"]
        AUTH[auth-service]
        HE[health-engine]
        AI[ai-orchestrator]
        PRAC[practitioner-service]
        CONTENT[content-service]
        NOTIF[notification-service]
        PAY["payments-service 🔒 stub until Ch.7 clears"]
    end

    subgraph Data
        PG[(PostgreSQL)]
        MONGO[(MongoDB)]
    end

    WEB & MOBILE & ADMIN --> GW
    GW --> AUTH & HE & AI & PRAC & CONTENT & NOTIF & PAY
    AUTH --> PG
    HE --> PG & MONGO
    AI --> MONGO
    PRAC --> PG
    CONTENT --> MONGO
```

Full architecture detail: [`docs/engineering/architecture/system-architecture.md`](./docs/engineering/architecture/system-architecture.md).

## Repository Structure

```
aaroh/
├── docs/           Constitution, product, research, design, engineering, AI, legal, security docs
├── apps/           web, mobile, admin
├── services/       backend microservices (FastAPI)
├── packages/       shared code
├── database/       Postgres + MongoDB schemas and migrations
├── infrastructure/ Terraform, Docker, Kubernetes, CI/CD
├── design-assets/  brand, icons, illustrations
├── content/        wellness content library, practitioner directory, crisis resources
└── testing/        unit, e2e, Playwright QA
```

Full explanation of every folder: [`docs/repository-architecture.md`](./docs/repository-architecture.md).

## Getting Started

Aaroh is currently in **pre-alpha**, pre-team. There is no public onboarding flow yet. If you've been given repository access:

1. Read the [Constitution](./docs/constitution/00-north-star.md) first. Every contribution is measured against it.
2. Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the PR and review process.
3. Backend setup: [`services/README.md`](./services/README.md)
4. Web app setup: [`apps/web/README.md`](./apps/web/README.md)

## Tech Stack

- **Frontend:** React (web), planned React Native or native Android for mobile
- **Backend:** FastAPI (Python)
- **Databases:** PostgreSQL (transactional/relational — auth, practitioners, billing) + MongoDB (flexible — health logs, content, AI conversation state)
- **Payments:** Razorpay (India-first, integration gated behind Ch.7 legal review)
- **Infra:** Docker, Kubernetes, Terraform

## References

- [The Constitution of Aaroh — Foundational Edition v1.0](./docs/constitution)
- [Aaroh Engineering Handbook](./docs/engineering/handbook)
- [LC-1 Design QA Report](./docs/design/qa-reports/LC-1-design-qa-report.md)

## Future Work

See [`ROADMAP.md`](./ROADMAP.md).

## Version History

See [`CHANGELOG.md`](./CHANGELOG.md).

---

<div align="center">

Maintained by the Aaroh founding team · [Code of Conduct](./CODE_OF_CONDUCT.md) · [Security Policy](./SECURITY.md)

</div>
