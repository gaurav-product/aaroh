# Operations
**Owner:** Operations · **Parent:** [`docs/`](../README.md)

## Purpose
The unglamorous documents that decide whether things work at 3am.

## Contents
| Path | Contents |
|---|---|
| `onboarding.md` | New contributor setup and access |
| `vendor-list.md` | Third-party processors and their data exposure - Razorpay, model provider, hosting |
| `incident-response.md` | Severity levels, on-call, postmortem process |

## Recurring operational tasks
| Task | Cadence | Why |
|---|---|---|
| Re-verify crisis helpline numbers | Quarterly | An expired number in a crisis path is a P0. See [`content/crisis-resources/`](../../content/crisis-resources/india-helplines.md) - next due 2026-10-24 |
| Dependency vulnerability review | Weekly (automated) | `.github/workflows/security-scan.yml` |
| Tier 3 log audit | Monthly | Confirm no sensitive health data reaching logs |

## Severity definitions
| Level | Definition |
|---|---|
| P0 | Crisis path broken, health data exposed, or unsafe guidance live |
| P1 | Core feature unavailable |
| P2 | Partial degradation |
| P3 | Cosmetic |

Note that P0 explicitly includes "unsafe guidance live" - a content problem, not just an availability problem.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
