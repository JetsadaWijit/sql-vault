# Accounts

The shared owner of data in this vault. Every other category points at these tables instead
of defining its own user or owner column.

## Templates

| Template | Tables | What it covers |
|---|---|---|
| [`accounts.md`](accounts.md) | `accounts`, `account_properties` | Who can own data (users, staff, parties, clans, agents, and so on) and the key-value properties of each. |

Create these tables first: the [`knowledge-base/`](../knowledge-base/) and
[`chat/`](../chat/) templates have foreign keys to `accounts`.
