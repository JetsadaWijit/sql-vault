# 1.0.0

First release of the SQL Vault.

## Added

- `accounts` and `account_properties` templates.
- Knowledge base and chat templates.

## Changed

Breaking for anyone who already created these tables from an earlier copy:

- Personal knowledge tables replace `user_id` with `account_type` and `account_id`.
- `chat_sessions` requires an owning account.
- `knowledge_contents` records an optional publisher account.

## Fixed

- Removed the wrong claim that SQLite cascades only one level.
