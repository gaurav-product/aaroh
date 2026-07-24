# Testing
**Owner:** QA + Engineering

## Purpose
All test suites. A health product's tests are not only a quality mechanism — for the safety paths they are the primary evidence that the product behaves as its Constitution promises.

| Path | Contents |
|---|---|
| [`unit/`](./unit) | Service and component unit tests |
| [`e2e/`](./e2e) | End-to-end user journeys |
| [`playwright/`](./playwright) | Browser automation, including the LC-1 screen suite |
| [`qa-reports/`](./qa-reports) | Manual QA output |

## Priority order
Not all tests matter equally here:

1. **Safety trigger tests.** Every category in [`safety-trigger-thresholds.md`](../docs/ai/safety/safety-trigger-thresholds.md) needs known-positive and known-negative cases. Highest priority in the repository.
2. **Crisis path degradation tests.** Verify resources render with the AI orchestrator down, the content service down, and the network offline.
3. **Adversarial trigger-suppression tests.** Attempt to disable safety triggers via prompt injection, roleplay framing, and long-conversation drift. These should fail to suppress.
4. **Tier 3 leakage tests.** Assert no sensitive health data appears in logs, analytics, or crash reports.
5. Everything else.

## Known environment artifact
Headless Chromium does not load the Material Symbols icon font, rendering ligatures as literal text (`arrow_upward` becomes 155px of text) and producing spurious overflow and sizing failures. These are **not real-browser bugs.** Confirm any layout failure in a real browser before filing it. Text assertions must be case-insensitive because of `text-transform: uppercase` on header labels.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
