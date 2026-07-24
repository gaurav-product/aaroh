# CI/CD
**Owner:** DevOps

## Purpose
Deployment scripts and pipeline configuration supporting the GitHub Actions workflows in [`.github/workflows/`](../../.github/workflows).

## Pipeline summary
| Workflow | Trigger | Gate |
|---|---|---|
| `ci.yml` | PR, push to main | Lint, test, security scan |
| `cd-staging.yml` | Push to `staging` | Requires a successful CI run on the same commit |
| `cd-production.yml` | Manual only | **Blocked on Milestone M3** by design |

## The production gate
`cd-production.yml` intentionally fails. It is not a bug or an unfinished stub. It exists so that shipping to production requires deliberately removing a gate and recording why — rather than production deploys becoming routine before Chapter 5 and 7 claims have been reviewed.

Remove it only when every row in the [citation tracker](../../docs/legal/ch5-ch7-citation-pass-tracker.md) reads `CLEARED`, and record the removal as an ADR.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
