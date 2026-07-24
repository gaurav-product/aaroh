# ADR-001: Monorepo over multiple repositories

**Status:** Accepted · **Date:** 2026-07-24 · **Decider:** Head of Product

## Context
Aaroh spans a web app, a planned mobile app, an admin console, seven or more backend services, shared UI components, and a large documentation tree. This could be one repository or many.

## Decision
Single repository containing `docs/`, `apps/`, `services/`, `packages/`, `database/`, `infrastructure/`, `content/`, and `testing/`.

## Alternatives considered
- **Repo per service.** Rejected: with a team of one to three, the coordination overhead of cross-repo changes vastly exceeds the isolation benefit. A single feature would touch four repositories.
- **Split docs from code.** Rejected: this is the specific failure mode Aaroh must avoid. Documentation drifting from implementation is how a health product ends up shipping behavior its own Constitution forbids. Co-location means a PR can change code and its governing doc together, and reviewers see both.

## Consequences
**Positive:** atomic cross-cutting changes; one CI pipeline; documentation and code reviewed together; `CODEOWNERS` can gate sensitive paths.

**Negative:** CI must use path filtering to avoid running everything on every change (implemented in `.github/workflows/ci.yml`); repository size will grow, and the LC-1 prototype HTML may need Git LFS.

**Revisit when:** a domain develops its own independent release cadence, or contributor count exceeds roughly six concurrent.

## References
- [`docs/repository-architecture.md`](../../repository-architecture.md)

## Change History
| Version | Date | Change |
|---|---|---|
| v1.0 | 2026-07-24 | Accepted |
