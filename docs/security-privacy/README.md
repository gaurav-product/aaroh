# Security & Privacy
**Owner:** Security · **Parent:** [`docs/`](../README.md)

## Purpose
Threat modelling, data classification, and privacy assessments. Kept separate from [`docs/legal/`](../legal) so engineering can proceed on security work without waiting on counsel.

## Contents
| Path | Contents |
|---|---|
| [`threat-model.md`](./threat-model.md) | STRIDE analysis plus threats specific to an AI health product |
| [`data-classification.md`](./data-classification.md) | Five tiers, Tier 0 public through Tier 4 crisis events |
| [`privacy-impact-assessments/`](./privacy-impact-assessments) | Per-feature PIAs |

## The rule that matters most
Data defaults to the **highest** plausible tier until explicitly classified lower, and classification propagates upward only. You cannot derive a lower-tier value from Tier 3 inputs.

## Related
Vulnerability reporting: [`SECURITY.md`](../../SECURITY.md). Clinical-safety concerns go through the clinical content review issue template instead - they are a different class of problem.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
