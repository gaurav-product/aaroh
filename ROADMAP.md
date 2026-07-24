# Aaroh Roadmap

## Purpose
Give every contributor, and eventually every investor or regulator, a single honest view of what exists, what's in progress, and what's gated — and *why* it's gated.

## Background
Aaroh's roadmap is unusual in one respect: two milestones (M7, and parts of M3) are deliberately **not** on a calendar. They are gated on external legal/regulatory review completing, not on engineering velocity. This roadmap makes that gating visible rather than hiding it behind vague "TBD" dates.

## Goals
- One page that answers "what's real today" without spin
- Make regulatory gating structurally visible, not an asterisk buried in a doc
- Give engineering, design, and content a shared sense of sequencing

## Scope
Product and engineering milestones from repository inception through public launch. Does not cover post-launch feature roadmap (that begins in `docs/product/backlog/` once M8 is reached).

## Milestones

### ✅ M0 — Constitutional Foundation
The Constitution of Aaroh (Foundational Edition v1.0) — 12 source files, ~156,000 words — defines mission, the definition of health, product philosophy, and trust principles. This is the root every later decision is checked against.

### ✅ M1 — LC-1 Prototype Freeze
A self-contained HTML prototype: 37 screens, 304 interactive elements, verified with Playwright. Established the bone/forest-green/gold visual identity and the Source Serif 4 + Geist typography system.

### ✅ M2 — Engineering Handbook
21-document handbook covering the React/FastAPI/MongoDB+Postgres architecture, ready to guide implementation.

### 🔲 M3 — Ch.5 & Ch.7 Legal Citation Pass
Formal legal/regulatory review of every clinical boundary claim (Ch.5) and commercial claim (Ch.7) in the Constitution. Tracked live in [`docs/legal/ch5-ch7-citation-pass-tracker.md`](./docs/legal/ch5-ch7-citation-pass-tracker.md). **Gates M7 and public repository visibility.**

### 🟡 M4 — Backend Foundation
Auth service, health-engine skeleton, database provisioning (Postgres + MongoDB), API gateway. See [`services/README.md`](./services/README.md).

### 🔲 M5 — AI Orchestrator v1
Implementation of the Understand → Explain → Recommend → Support loop with live safety triggers and crisis-escalation protocol.

### 🔲 M6 — Closed Beta
Real users, non-commercial. Checkout and managed-care network remain stubbed.

### 🔒 M7 — Commercial Unlock
Razorpay payment integration and practitioner network go live. **Cannot start until M3 is complete.**

### 🔲 M8 — Public Launch
Public-facing parts of the product (and potentially the repository) go public.

## Assumptions
- Team remains small (1–3 contributors) through M4; roadmap will be revisited once headcount grows.
- Legal review (M3) is external and its timeline is outside engineering's control — it is treated as a hard dependency, not a soft one.

## Decisions
- M7 is explicitly blocked on M3 in tooling (label: `regulatory-review-required`), not just in this document, so the dependency can't be silently skipped under deadline pressure.

## References
- [Constitution — Chapter 5: Clinical & Regulatory Boundaries](./docs/constitution/05-clinical-regulatory-boundaries.md)
- [Constitution — Chapter 7: Commercial Principles](./docs/constitution/07-commercial-principles.md)
- [Repository Architecture](./docs/repository-architecture.md)

## Future Improvements
- Add a post-launch (M8+) feature roadmap once the team has real usage data to prioritize against.
- Add rough timeline estimates once M3's external dependency has a known duration.

## Change History
| Version | Date | Change |
|---|---|---|
| v1.0 | 2026-07-24 | Initial roadmap published |
