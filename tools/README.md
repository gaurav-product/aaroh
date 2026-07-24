# Tools
**Owner:** Engineering

## Purpose
Internal developer tooling that is more substantial than a script — anything with its own dependencies or interface.

## Candidates
- **Content library validator** — checks every entry has a citation or an explicit `ASSUMPTION — VALIDATION REQUIRED` marker, and that contraindication fields are populated
- **Documentation link checker** — extends the CI check to validate cross-references between docs
- **Data classification linter** — verifies every schema field carries a tier annotation

## Distinction from `scripts/`
`scripts/` holds things you run. `tools/` holds things you maintain.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
