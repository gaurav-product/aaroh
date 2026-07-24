# Shared Configuration
**Owner:** Engineering · **Status:** Not started

## Purpose
Single source for lint, format, and build configuration, so standards are enforced identically everywhere.

## Contents
- ESLint and Prettier configuration (TypeScript/React)
- Ruff and Black configuration (Python)
- Shared TypeScript compiler options

## Enforced in CI
See [`.github/workflows/lint.yml`](../../.github/workflows/lint.yml). Configuration that is not enforced in CI is a suggestion, not a standard.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
