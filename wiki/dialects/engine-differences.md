# Engine differences

The templates are dialect-neutral SQL. Change these points for your engine.

## Vector type

`VECTOR(1536)` is a placeholder, not a real type. Replace it in every template you use.

| Engine | Type to use |
|---|---|
| PostgreSQL with pgvector | `vector(1536)`. Needs the extension, and an `ivfflat` or `hnsw` index on `embedding` for fast search. |
| MySQL 9+ | `VECTOR(1536)`. Check the distance function names for your release. |
| SQLite | `BLOB`, or `TEXT` holding a JSON array. The application compares the vectors. |
| SQL Server | `VARBINARY(MAX)`, or `VARCHAR(MAX)` holding JSON. |

The width must match your embedding model. `1536` is the width of
`openai/text-embedding-3-small`; `qwen/qwen3-embedding-8b` produces 4096. Change every vector
column together, and re-embed the stored rows when you change model.

`TEXT` with a JSON array works on every engine. The cost is that the application compares
vectors, and reads every candidate row unless the query narrows them first.

## Generated integer ids

`chat_messages.id` is declared as a bare `INTEGER` primary key. Add your engine's way of
generating the value:

| Engine | Add to the `id` column |
|---|---|
| SQLite | `AUTOINCREMENT`, written after `PRIMARY KEY` on the column |
| PostgreSQL | `GENERATED ALWAYS AS IDENTITY` |
| MySQL | `AUTO_INCREMENT` |
| SQL Server | `IDENTITY(1,1)` |

SQLite generates a value for `INTEGER PRIMARY KEY` without `AUTOINCREMENT`, but can then reuse
the id of a deleted highest row.

## Foreign keys on SQLite

SQLite ignores every `FOREIGN KEY` until you run this on each connection:

```sql
PRAGMA foreign_keys = ON;
```

Without it, orphan rows are accepted and no cascade runs, so deleted content can still match
searches. PostgreSQL and MySQL (InnoDB) enforce foreign keys by default.
