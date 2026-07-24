# Contributing to Aaroh

## Purpose
Define how anyone — today, mostly the founding team; eventually, a wider set of contributors — proposes, reviews, and merges changes to Aaroh, in a way that keeps the product aligned with its Constitution and safe for the people who will eventually use it.

## Before You Start

Read these, in order, before opening any PR:

1. [The Constitution of Aaroh](./docs/constitution/00-north-star.md) — especially [`03-product-philosophy.md`](./docs/constitution/03-product-philosophy.md) (the Understand → Explain → Recommend → Support invariant)
2. [`docs/repository-architecture.md`](./docs/repository-architecture.md) — where things live and why
3. [`SECURITY.md`](./SECURITY.md) — if your change touches auth, data handling, or PII

## Types of Contributions

| Type | Where it lives | Extra requirement |
|---|---|---|
| Documentation | `docs/` | Follow the standard Purpose/Background/Goals/Scope/Assumptions/Decisions/References/Future Improvements/Change History structure |
| Product decisions | `docs/product/decision-log/` | One ADR per irreversible or costly decision |
| Clinical/wellness content | `content/` | Requires clinical-advisor review before merge — see below |
| Application code | `apps/`, `services/`, `packages/` | Tests required; see `testing/` |
| Infrastructure | `infrastructure/` | Requires a second reviewer with infra access |

## The Two Non-Negotiable Gates

Aaroh sits close to people's health, so two categories of change get extra process, regardless of who's contributing:

**1. Constitutional-alignment check.** Any PR touching `docs/constitution/`, `services/ai-orchestrator/`, or `services/health-engine/` must answer, in the PR description: *does this respect Understand → Explain → Recommend → Support, and does it avoid diagnosing or guaranteeing outcomes?* If the answer is unclear, it doesn't merge until it's clear.

**2. Regulatory flag.** Any PR touching pricing, clinical claims, or the practitioner network (Chapter 5 / Chapter 7 territory) gets the `regulatory-review-required` label and needs sign-off referenced in [`docs/legal/ch5-ch7-citation-pass-tracker.md`](./docs/legal/ch5-ch7-citation-pass-tracker.md) before merge.

## Workflow

1. **Branch.** `feature/<slug>`, `fix/<slug>`, or `docs/<slug>`, cut from `main`.
2. **Commit.** Follow [Conventional Commits](https://www.conventionalcommits.org): `feat(health-engine): ...`, `fix(auth-service): ...`, `docs(constitution): ...`.
3. **Open a PR** using the template — it will prompt for the constitutional-alignment check and regulatory flag automatically.
4. **CI must pass** — lint, tests, and security scan (see `.github/workflows/`).
5. **Review.** At minimum one reviewer; two if the PR touches `docs/constitution/`, `docs/legal/`, or any service handling health data (CODEOWNERS enforces this).
6. **Merge.** Squash-merge to keep `main` history readable.

## Documentation Standard

Every substantive markdown document uses:

```
## Purpose
## Background
## Goals
## Scope
## Assumptions
## Decisions
## References
## Future Improvements
## Change History
```

Any unverified figure, statistic, or claim must be labeled `ASSUMPTION — VALIDATION REQUIRED` with a primary source cited before it can be removed.

## Code Style

- Python (services): `black` + `ruff`, enforced in CI
- TypeScript/React (apps): `eslint` + `prettier`, enforced in CI
- Commit messages: Conventional Commits, scope matching the folder touched

## Reporting Issues

Use the appropriate [issue template](./.github/ISSUE_TEMPLATE). Security vulnerabilities should **not** go through public issues — see [`SECURITY.md`](./SECURITY.md).

## Code of Conduct

All contributors are expected to follow the [Code of Conduct](./CODE_OF_CONDUCT.md).

## References
- [`docs/engineering/handbook`](./docs/engineering/handbook) — full engineering standards
- [`docs/product/decision-log`](./docs/product/decision-log) — precedent for how decisions get recorded

## Change History
| Version | Date | Change |
|---|---|---|
| v1.0 | 2026-07-24 | Initial contributing guide published |
