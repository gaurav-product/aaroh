# Constitution — Change History

## Purpose
Record every change to the Constitution across all chapters, in one place. Individual chapters carry their own change tables; this file is the consolidated view.

## Why a separate file
The Constitution is the root document. A change to it can invalidate downstream product, engineering, and content decisions. A consolidated history makes it possible to answer "what changed, when, and what did it break" without opening eight files.

## Amendment process
1. Constitutional changes require a PR touching `docs/constitution/`, which `CODEOWNERS` routes to the founder for mandatory review.
2. The PR must list every downstream document the change affects.
3. `MAJOR` version bump if a hard invariant changes (for example, the never-diagnose line). `MINOR` for new chapters. `PATCH` for citation or wording fixes.
4. Record the change here and in the chapter's own table.

## History
| Version | Date | Chapters | Change |
|---|---|---|---|
| v1.0 | — | 00–07 | Foundational Edition compiled (outside this repository) |
| — | 2026-07-24 | — | Repository placeholders created; no chapter content migrated |

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | File created |
