# Applications
**Owner:** Engineering + Design · **Status:** Not implemented

## Purpose
User-facing surfaces. All three consume the same API gateway and share design tokens from [`packages/ui-components`](../packages/ui-components).

| App | Audience | Status |
|---|---|---|
| [`web/`](./web) | End users, browser | Not started |
| [`mobile/`](./mobile) | End users, iOS/Android | Stack undecided |
| [`admin/`](./admin) | Internal operations | Not started |

## Shared rules
1. Design tokens come from the design system, never hardcoded. See [`docs/design/design-system/`](../docs/design/design-system).
2. Crisis resources ship in the client bundle as an offline fallback. Every client must render them with the network down.
3. No Tier 3 health data in analytics events, crash reports, or session replay — excluded at the SDK boundary, not filtered downstream.
4. Accessibility is not optional. Health products skew older than their designers assume.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
