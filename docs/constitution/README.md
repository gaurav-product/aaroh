# The Constitution of Aaroh

> **This folder is currently empty of chapter content, by design.** See "Migration status" below.
> **Owner:** Head of Product · **Change requires:** founder review (enforced via `CODEOWNERS`)

## Purpose

The Constitution is the root document of Aaroh. Every product decision, engineering decision, design choice, and piece of content in this repository must be traceable to it. It is not a mission statement or a marketing artifact — it is the document you consult when a decision is genuinely hard.

## Background

*The Constitution of Aaroh — Foundational Edition v1.0* exists as a compiled document (12 source files, ~156,000 words, ~123 formatted pages) held outside this repository. It was authored and led by the Head of Product. It is the canonical source; anything in this repository that contradicts it is wrong.

## Migration status

| Chapter | Migrate to repo? | Reason |
|---|---|---|
| 00 North Star | ✅ Ready | Bridge between Ch.2 and all product decisions |
| 01 Mission, Vision, Principles | ✅ Ready | No regulatory exposure |
| 02 Definition of Health | ✅ Ready | Foundational, non-clinical framing |
| 03 Product Philosophy | ✅ Ready | The Understand → Explain → Recommend → Support invariant |
| 04 User Trust Principles | ✅ Ready | No regulatory exposure |
| **05 Clinical & Regulatory Boundaries** | 🚫 **Hold** | Unreviewed clinical claims. Blocked on [`docs/legal/ch5-ch7-citation-pass-tracker.md`](../legal/ch5-ch7-citation-pass-tracker.md) |
| 06 Privacy by Design | ⚠️ Review first | Cross-check against DPDP Act obligations before publishing |
| **07 Commercial Principles** | 🚫 **Hold** | Unreviewed commercial claims. Same blocker as Ch.5 |

**Why these files are not generated here:** the Constitution's text is authored work held by its author. It must be migrated, not regenerated. A regenerated "Constitution" — however plausible — would be a counterfeit source of truth for a health product, and the worst possible thing to place at the root of this repository. Two documents both claiming to be canonical is a failure mode with no clean recovery.

## Migration procedure

1. Split the compiled document back into per-chapter markdown files, named `00-north-star.md` through `07-commercial-principles.md` (kebab-case, zero-padded — see `CONTRIBUTING.md`).
2. Append the standard `## Change History` table to each, preserving the original version and date.
3. Commit chapters 00–04 in one PR titled `docs(constitution): migrate chapters 00-04`.
4. Hold 05 and 07 until their tracker rows read `CLEARED`.
5. Review 06 against `docs/security-privacy/` for consistency, then migrate.
6. Add `CHANGE_HISTORY.md` to this folder recording the migration itself.

## The definition of health (summary reference)

Chapter 2 defines health as: dynamic, deeply personal, lifelong, multidimensional, relational, evidence-informed, continuously shaped through participation, supported by healthcare, and strengthened through coordination.

This summary exists only for quick reference and cross-linking. **It is not the definition** — the chapter is. If they diverge, the chapter wins.

## What belongs in this folder

Only constitutional chapters and their change history. Product decisions go in [`docs/product/decision-log/`](../product/decision-log). Research goes in [`docs/research/`](../research). Interpretation and application go in the documents that cite the Constitution, not in the Constitution itself.

## References

- [`docs/legal/ch5-ch7-citation-pass-tracker.md`](../legal/ch5-ch7-citation-pass-tracker.md)
- [`docs/repository-architecture.md`](../repository-architecture.md)
- [`CONTRIBUTING.md`](../../CONTRIBUTING.md)

## Future Improvements

- Once migrated, add a per-chapter index with one-line summaries for navigation.

## Change History

| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Folder created with migration plan. No chapter content yet. |
