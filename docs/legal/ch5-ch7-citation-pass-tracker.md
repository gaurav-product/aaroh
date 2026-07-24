# Chapter 5 & Chapter 7 Citation Pass Tracker

> **This file is the gate.** No claim listed here may appear in public-facing product, marketing, or documentation until its row reads `CLEARED`.
> **Owner:** Head of Product · **Reviewer:** external legal counsel (not yet engaged) + clinical advisor
> **Blocks:** Milestone M7 (Commercial Unlock), and migration of Constitution Chapters 5 and 7 into this repository.

## Purpose

Turn "pending legal review" from a vague status into a trackable, auditable checklist. Every clinical boundary claim (Chapter 5) and commercial claim (Chapter 7) in the Aaroh Constitution gets a row. A row moves to `CLEARED` only when a named reviewer has signed off and a primary source or legal basis is recorded.

## Background

The Constitution of Aaroh — Foundational Edition v1.0 was written as a product and philosophical document, not a regulatory one. Chapters 5 and 7 make statements about what Aaroh will and will not do clinically, and about how it will charge and structure care relationships. Those statements have legal weight in India's regulatory environment. Until reviewed, they are internal drafts.

## Status Legend

| Status | Meaning |
|---|---|
| `NOT STARTED` | Claim identified, not yet reviewed |
| `IN REVIEW` | With a reviewer |
| `NEEDS REWRITE` | Reviewer flagged; claim must change |
| `CLEARED` | Signed off, source recorded, safe to publish |

## Chapter 5 — Clinical & Regulatory Boundaries

| # | Claim / topic | Status | Reviewer | Basis / source | Notes |
|---|---|---|---|---|---|
| 5.1 | Aaroh does not diagnose | `NOT STARTED` | — | — | Core invariant; needs confirmation that product behavior matches the legal definition of diagnosis |
| 5.2 | Aaroh does not prescribe or advise on medication | `NOT STARTED` | — | — | Ties to Category E in `docs/ai/safety/safety-trigger-thresholds.md` |
| 5.3 | Aaroh does not guarantee health outcomes | `NOT STARTED` | — | — | Check against advertising/consumer-protection standards |
| 5.4 | Positioning as "wellness" rather than a medical device | `NOT STARTED` | — | — | **Highest-risk item.** Determines whether Aaroh falls under medical-device or telemedicine regulation |
| 5.5 | Yoga therapy recommendations and evidence claims | `NOT STARTED` | — | — | Aaroh's differentiator; every efficacy claim needs a primary source |
| 5.6 | Ayurveda content, evidence tiers, and safety/contraindication statements | `NOT STARTED` | — | — | Distinct regulatory regime from allopathic content |
| 5.7 | Crisis handling and duty-of-care obligations | `NOT STARTED` | — | — | Blocks the open questions in `crisis-escalation-protocol.md` |
| 5.8 | Handling of minor users | `NOT STARTED` | — | — | Currently unspecified anywhere; must be resolved before any public signup |
| 5.9 | Health data handling under India's DPDP Act | `NOT STARTED` | — | — | Coordinate with `docs/security-privacy/` |
| 5.10 | Practitioner credentialing and verification claims | `NOT STARTED` | — | — | Applies to the practitioner directory in `content/` |

## Chapter 7 — Commercial Principles

| # | Claim / topic | Status | Reviewer | Basis / source | Notes |
|---|---|---|---|---|---|
| 7.1 | Subscription pricing and what it entitles a user to | `NOT STARTED` | — | — | Must not imply clinical service |
| 7.2 | Refund, cancellation, and auto-renewal terms | `NOT STARTED` | — | — | Consumer-protection requirements |
| 7.3 | Practitioner consultation booking and fee structure | `NOT STARTED` | — | — | Fee-splitting with practitioners has regulatory implications |
| 7.4 | Managed-care network positioning | `NOT STARTED` | — | — | Sealed as a stub in product; keep sealed |
| 7.5 | Payment processing and data handling (Razorpay) | `NOT STARTED` | — | — | See `docs/product/decision-log/ADR-003` |
| 7.6 | Wellness Store / product commerce claims | `NOT STARTED` | — | — | Any product efficacy claim needs its own source |
| 7.7 | Family / multi-user billing | `NOT STARTED` | — | — | Consent implications when one person pays for another's health account |
| 7.8 | Marketing claims about outcomes or efficacy | `NOT STARTED` | — | — | Gates all of `docs/marketing/` |

## How This Gate Is Enforced

1. Any PR touching these topics gets the `regulatory-review-required` label.
2. `CODEOWNERS` routes `docs/legal/` and the commercial service paths to a required reviewer.
3. `services/payments-service/` stays a stub interface with the Razorpay implementation behind a feature flag defaulting to off, until 7.1–7.7 read `CLEARED`.
4. Constitution Chapters 5 and 7 are **not migrated into this public repository** until their rows clear. See [`docs/constitution/README.md`](../constitution/README.md).

## Assumptions

- `ASSUMPTION — VALIDATION REQUIRED:` this list is derived from the known chapter scope and is very likely incomplete. Counsel should be asked to add rows, not just fill them.
- No reviewer is currently engaged. Until one is, every row stays `NOT STARTED` by definition.

## Decisions

| Decision | Rationale |
|---|---|
| Tracker created before counsel is engaged | Makes the gap visible and gives counsel a ready work list, reducing billable discovery time |
| Item 5.4 flagged highest-risk | The wellness-vs-medical-device line determines which entire regulatory regime applies |
| Chapters 5 and 7 excluded from the public repo for now | The repository is public; unreviewed clinical and commercial claims should not be |

## References

- [`docs/constitution/README.md`](../constitution/README.md)
- [`docs/ai/safety/safety-trigger-thresholds.md`](../ai/safety/safety-trigger-thresholds.md)
- [`ROADMAP.md`](../../ROADMAP.md) — M3, M7

## Future Improvements

- Add a `date cleared` and `re-review due` column once rows begin clearing; regulatory positions expire.

## Change History

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Tracker created. 18 rows identified. No reviewer engaged. |
