# Shared Packages
**Owner:** Engineering · **Status:** Not started

## Purpose
Code shared across apps and services, so web, mobile, and admin cannot drift apart.

| Package | Contents |
|---|---|
| [`ui-components/`](./ui-components) | Design-system components |
| [`shared-types/`](./shared-types) | Type definitions shared between frontend and backend |
| [`config/`](./config) | Shared lint, format, and build configuration |

## Rule
A component or type belongs here the moment it is needed in two places — not before. Premature extraction into shared packages produces abstractions that fit nothing well.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
