# Docker
**Owner:** DevOps

## Purpose
Container definitions for each service, plus local development composition.

## Conventions
- Multi-stage builds; production images contain no build tooling
- Non-root user in every image
- Pinned base image digests, not floating tags — a moving base image is an unreviewed dependency change
- `docker-compose.yml` for local dev, bringing up PostgreSQL and MongoDB alongside services

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
