---
name: sql-vault-accounts
description: Task record for the shared accounts tables and moving every template onto them.
status: done
---

# Shared accounts tables

Approved by the owner in advance, plan and merge.

## Confirmed task list

| # | Task | Branch | Files | PR |
|---|---|---|---|---|
| 1 | Accounts template | `feat/account` | `accounts/`, root `README.md`, this record | #3 |
| 2 | Move templates onto accounts | `feat/account-ownership` | `chat/`, `knowledge-base/`, READMEs | #4 |
| 3 | Release 1.0.0 | `release/1.0.0` | `wiki/logs/1/0/0/`, this record | the `Release 1.0.0` pull request |

## Decisions

- `account_id` is `VARCHAR(36)` (UUID), not auto-increment: portable and client-generated.
- The account key is `(account_type, account_id)`, as the owner drew it.
- `account_properties` is key-value. The owner named only the two foreign key columns.
- Chat sessions and personal knowledge are owned by an account and cascade with it.
- Global knowledge records an optional publisher that is set to NULL when deleted, so shared
  text outlives the account.
- Version 1.0.0: first release, no earlier tag.

## Entries

### Task 1 — `feat/account`

Added `accounts/` with `accounts` and `account_properties`, and listed it in the root README.

### Task 2 — `feat/account-ownership`

Personal knowledge, chat sessions and global knowledge now reference `accounts`. `user_id` is
gone. Removed the claim that SQLite cascades only one level: SQLite 3.55 deleted a
three-level chain with no orphans.

### Task 3 — `release/1.0.0`

Squash-merged #3 and #4, added the 1.0.0 changelog. Tag `v1.0.0` follows the merge. No CI creates tags.
