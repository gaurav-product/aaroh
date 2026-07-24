# Scripts
**Owner:** Engineering

## Purpose
Recurring developer and operational scripts.

## Expected contents
| Script | Purpose |
|---|---|
| `verify-crisis-resources.py` | Check helpline numbers against sources; fail if the verification date has expired |
| `check-tier3-logging.py` | Scan for Tier 3 field names in log statements |
| `split-handbook.py` | Split the single-file Engineering Handbook into 21 documents during migration |
| `seed-local.py` | Populate local databases with synthetic data |

## Rule
Any script that touches production data requires the same review as production code. A one-off script is still code that ran against real health records.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
