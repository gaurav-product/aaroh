# Documentation Migration Checklist

## Purpose
Track the migration of Aaroh's existing authored documents - which live outside this repository - into the `docs/` tree.

## Background
Substantial Aaroh documentation already exists as standalone files. This repository was created after those documents. Migration is a copy-and-restructure task for their author; it is not a regeneration task. Regenerating authored work would create competing sources of truth.

## Checklist

| Document | Existing form | Destination | Status | Blocker |
|---|---|---|---|---|
| Constitution, Ch. 00-04 | Compiled Word document | `docs/constitution/00-...04-*.md` | Not started | None - ready to migrate |
| Constitution, Ch. 06 | Same | `docs/constitution/06-privacy-by-design.md` | Not started | Cross-check vs `docs/security-privacy/` first |
| Constitution, Ch. 05 and 07 | Same | `docs/constitution/` | **Hold** | [Citation pass tracker](./legal/ch5-ch7-citation-pass-tracker.md) |
| Engineering Handbook (21 docs) | Single `handbook.md`, all 21 sections | `docs/engineering/handbook/` | Not started | Recommend splitting into 21 files |
| LC-1 Design QA Report | Standalone markdown | `docs/design/qa-reports/LC-1-design-qa-report.md` | Not started | None |
| LC-1 prototype | Self-contained HTML, 37 screens | `docs/design/prototypes/lc-1/` | Not started | Large file - consider Git LFS |
| Product and engineering backlogs | Standalone markdown | `docs/product/backlog/` | Not started | None |
| 48-action content library | Spec | `content/wellness-content-library/` | Not started | Each entry needs citation review |
| Practitioner directory (8 practitioners) | Spec | `content/practitioner-directory/` | Not started | Re-confirm consent before publishing to a public repo |

## Procedure for each migration
1. Copy the file in without editing its substance.
2. Rename to kebab-case per `CONTRIBUTING.md`.
3. Append the standard `## Change History` table, preserving original version and date.
4. Add cross-links to related documents.
5. One PR per document group, using the commit convention `docs(<scope>): migrate <document>`.

## Important
Two items need a decision before they enter a **public** repository:
- **Practitioner directory:** the 8 practitioners consented to inclusion in the product. Publishing their names in a public GitHub repository is a different act. Re-confirm consent scope first.
- **Content library:** any efficacy claim becomes a public claim. Route through the citation tracker.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Checklist created |
