# PRD: <Feature Name>

**Status:** Draft | In Review | Approved | Shipped · **Owner:** · **Date:**

## Purpose
One paragraph. What user problem does this solve?

## Background
What exists today, and why is it insufficient?

## Goals
- Measurable outcome 1
- Measurable outcome 2

### Non-goals
Explicitly state what this feature will not do. This section prevents scope creep more than any other.

## Constitutional alignment
**Required section.** Which step of Understand -> Explain -> Recommend -> Support does this serve? Confirm it does not diagnose or guarantee outcomes. If the answer is unclear, the feature is not ready for a PRD.

## Regulatory check
Does this touch pricing, clinical claims, or the practitioner network? If yes, link the relevant row in `docs/legal/ch5-ch7-citation-pass-tracker.md`. Do not proceed to implementation until it reads CLEARED.

## Safety considerations
Which safety trigger categories apply? Can this feature surface a recommendation that could be contraindicated?

## Scope
What is in, what is out, what is deferred.

## User stories
As a <persona>, I want <capability> so that <outcome>.

## Data
Which fields are created or read? Classify each per `docs/security-privacy/data-classification.md`. Any new field must be classified in the same PR.

## Assumptions
Label unverified figures `ASSUMPTION - VALIDATION REQUIRED`. Label undecidable items `BLOCKED` with the blocker named.

## Decisions
| Decision | Rationale |
|---|---|

## Success metrics
How will we know this worked? Avoid engagement proxies - see `docs/product/metrics/north-star-metric.md`.

## References

## Future Improvements

## Change History
| Version | Date | Change |
|---|---|---|
