---
name: sql-vault-docs
description: Task record for giving each documented fact one home under wiki/.
status: done
---

# One home for each documented fact

Approved by the owner, plan and merge.

| # | Task | Branch | Files |
|---|---|---|---|
| 1 | Wiki pages, remove repeated text | `docs/wiki` | `wiki/`, READMEs, templates |
| 2 | Release 1.0.1 | `release/1.0.1` | `wiki/logs/1/0/1/`, this record |

## Decisions

- Templates stay in their category folders: they are the product, not pages about it.
- Facts about database engines live only in `wiki/dialects/engine-differences.md`.

## Entries

### Task 1 — `docs/wiki`

Added the engine differences and writing templates pages. Cut the root README to an overview
and removed text repeated across templates. No SQL changed.

### Task 2 — `release/1.0.1`

Squash-merged #6 and added the 1.0.1 changelog. The owner pushes tag `v1.0.1`.
