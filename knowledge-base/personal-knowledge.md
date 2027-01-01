# Personal Knowledge Tables

Knowledge scoped to one account, stored as text in one table and as vectors in another.

## Objective

Define the personal counterparts of the global knowledge tables, so that each account's own
notes, drafts, and corrections are versioned and embedded under the same rules — and
kept separate from both the shared knowledge and from every other account.

Create [`accounts`](../accounts/accounts.md) first.

The structure is deliberately the same shape as
[`global-knowledge.md`](global-knowledge.md): a content table and an embedding table,
each keyed by version, each carrying one row per embedding model. The only structural
difference is that `(account_type, account_id)` leads the key. The column definitions are therefore not
restated here beyond what the shared design fixes; read that file for the reasoning
behind the content/embedding split, the composite key, the cascade, and the vector type.

## SQL Statement

```sql
CREATE TABLE personal_knowledge_contents (
    account_type  VARCHAR(50)  NOT NULL,
    account_id    VARCHAR(36)  NOT NULL,
    knowledge_key VARCHAR(255) NOT NULL,
    version       INTEGER      NOT NULL,
    content       TEXT         NOT NULL,
    created_at    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (account_type, account_id, knowledge_key, version),
    FOREIGN KEY (account_type, account_id)
        REFERENCES accounts (account_type, account_id)
        ON DELETE CASCADE
);

CREATE TABLE personal_knowledge_embeddings (
    account_type  VARCHAR(50)  NOT NULL,
    account_id    VARCHAR(36)  NOT NULL,
    knowledge_key VARCHAR(255) NOT NULL,
    version       INTEGER      NOT NULL,
    model_name    VARCHAR(255) NOT NULL,
    embedding     VECTOR(1536) NOT NULL,
    PRIMARY KEY (account_type, account_id, knowledge_key, version, model_name),
    FOREIGN KEY (account_type, account_id, knowledge_key, version)
        REFERENCES personal_knowledge_contents (account_type, account_id, knowledge_key, version)
        ON DELETE CASCADE
);

CREATE INDEX idx_personal_knowledge_embeddings_model
    ON personal_knowledge_embeddings (account_type, account_id, model_name);
```

## Explanation

### The account leads the key

The primary key is `(account_type, account_id, knowledge_key, version)`, and the embedding
table references all four. The first two reference [`accounts`](../accounts/accounts.md),
so a row cannot belong to an account that does not exist. Two consequences follow.

First, two accounts may hold the same `knowledge_key` at the same `version` without
colliding. A personal note is scoped to its account, so one user's `meeting-notes-2026` is
unrelated to anyone else's, and a clan or a party can keep its own.

Second, a global key and a personal key are not the same namespace. A personal
`how-to-reset` is a different thing from the global one in `knowledge_contents`, and nothing
in this schema merges or shadows it. A search that reads both must decide which wins, and
that decision is the application's, not the database's.

### Everything else is inherited

`content`, `created_at`, `version`, and the one-row-per-model rule behave exactly as in
[`global-knowledge.md`](global-knowledge.md). That file is the single definition of why
content and embeddings are separate tables, why `version` is part of the key rather than
an overwritten column, and why `ON DELETE CASCADE` is present. Restating those reasons
here would produce two explanations to keep in step, and this vault's rule is one
definition per table.

The `VECTOR(1536)` placeholder carries the same caveat: substitute the real type per
engine, and keep the dimension matched to the model.

### The composite index

`idx_personal_knowledge_embeddings_model` is on `(account_type, account_id, model_name)`,
not on `model_name` alone. Every query against this table is scoped to one account, so
leading with the account lets the engine narrow to its vectors before considering model.

The schema does not restrict reads. Check that every query on these tables filters by
`account_type` and `account_id`: one that does not returns other accounts' knowledge.

### Cascade and enforcement

Deleting an account deletes its personal knowledge, and deleting a knowledge row deletes its
vectors.

As with the global tables, foreign keys are not self-enforcing. SQLite needs
`PRAGMA foreign_keys = ON` per connection. Where that pragma is not set, deleting a
personal knowledge row leaves its embeddings behind, and those vectors remain
searchable.
