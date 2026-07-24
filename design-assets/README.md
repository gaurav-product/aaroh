# Design Assets
**Owner:** Design

## Purpose
Raw visual assets. Distinct from [`docs/design/`](../docs/design), which holds the *reasoning* — this folder holds the *files*.

| Path | Contents |
|---|---|
| [`brand/`](./brand) | Logo, wordmark, brand marks |
| [`figma-exports/`](./figma-exports) | Exported artboards and specs |
| [`icons/`](./icons) | Icon set |
| [`illustrations/`](./illustrations) | Illustration assets |

## Rules
1. Source files (`.fig`, `.sketch`) are gitignored — use Git LFS or link to the Figma source instead. Binary design files bloat history permanently.
2. Every exported asset records which Figma frame it came from, so it can be regenerated.
3. Icon licensing must be verified. The prototype uses Material Symbols; confirm the licence permits production use at scale before launch.

## Change History
| Version | Date | Change |
|---|---|---|
| v0.1 | 2026-07-24 | Created |
