# Chat Message Embeddings

Vectors for chat messages, one row per message per embedding model.

## Objective

Define the table that holds message vectors, so a single message can carry embeddings
from several models at once, and so deleting a message takes its vectors with it.

The design is the same content/embedding split used by the knowledge base in
[`../knowledge-base/`](../knowledge-base/) — vectors stored apart from the text they were
generated from, keyed per model. The reasoning behind that split is written once, in
[`../knowledge-base/global-knowledge.md`](../knowledge-base/global-knowledge.md), and is
not repeated here. What is specific to chat is the shape of the key and the cascade.

## SQL Statement

```sql
CREATE TABLE chat_message_embeddings (
    message_id INTEGER      NOT NULL,
    model_name VARCHAR(255) NOT NULL,
    embedding  VECTOR(1536) NOT NULL,
    PRIMARY KEY (message_id, model_name),
    FOREIGN KEY (message_id) REFERENCES chat_messages (id) ON DELETE CASCADE
);

CREATE INDEX idx_chat_message_embeddings_model
    ON chat_message_embeddings (model_name);
```

## Explanation

### The composite primary key

`(message_id, model_name)` is the primary key, so one message holds one vector per model
and nothing more.

Putting `model_name` in the key is what makes multi-model support possible without
duplication. Re-embedding a message with a model that already has a row for it is a
constraint violation rather than a second row — and that is the behaviour you want,
because a duplicate vector for the same message comes back twice in a search and skews
the ranking. It also lets a reindex run safely: new-model rows go in beside old-model
rows, and the old ones are deleted when the reindex finishes.

The alternative — a `model_name` column outside the key, with duplicates permitted —
turns every re-embedding mistake into a silently wrong search result, and there is no
cheap way to find the duplicates afterwards.

### The vector column

`embedding` is a placeholder type. Replace it as
[engine differences](../wiki/dialects/engine-differences.md#vector-type) describes.

### The cascade

`ON DELETE CASCADE` on `message_id` removes a message's vectors when the message is
deleted. Cascades chain, so deleting a session, or the account that owns it, also reaches
this table.

### The index

`idx_chat_message_embeddings_model` on `model_name` is the same index the knowledge
tables carry. A vector search asks which model to search and compares only that model's
vectors; without this index every query compares across all models, mixing rankings that
were never comparable.

Note what this index cannot do: it narrows by model, not by session. Finding the
embeddings for one conversation means joining through `chat_messages` on `session_id`,
which uses the index in
[`session-messages.md`](session-messages.md) § `chat_messages`.
