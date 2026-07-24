# Engineering Handbook
**Owner:** Engineering · **Status:** ⚠️ MIGRATION REQUIRED

## ⚠️ This is a placeholder
The Aaroh Engineering Handbook exists as a completed document outside this repository — a single file containing all 21 documents in dependency order. Copy it here. Do not regenerate it.

## Recommended migration approach
Split the single file into 21 markdown documents, one per section, numbered `01-` through `21-`. A `scripts/split-handbook.py` helper is listed in [`scripts/README.md`](../../../scripts/README.md).

Splitting is worth the effort: a single file containing 21 documents cannot be reviewed, linked to, or diffed meaningfully in pull requests.

## Handbook conventions — used repository-wide
Two markers from the Handbook are load-bearing throughout this repository:

- **ASSUMPTION** — a reasonable engineering default chosen where source documents are silent. Revisitable; never presented as fact.
- **BLOCKED** — a decision that cannot responsibly be made yet, because it depends on clinical review, legal counsel, or willingness-to-pay validation. Surfaced, never guessed.

Commercial features (pricing, checkout, managed-care network, family billing) are **BLOCKED by design** and appear only as interfaces to be filled once validated.

## Target stack per the Handbook
React frontend · FastAPI (Python) backend · MongoDB document store, with PostgreSQL added where relational integrity for consent and audit is required — see [ADR-002](../../product/decision-log/ADR-002-dual-datastore.md).

## Ground truth the Handbook works from
The frozen LC-1 prototype simulates all backend behaviour in the browser. The Handbook specifies making it real.

## Change History
| Version | Date | Change |
|---|---|---|
| — | 2026-07-24 | Placeholder created |
