# Chat

Table structures for chat history: the conversations, the messages inside them, and the
vectors generated from those messages.

## Templates

| Template | Tables | What it covers |
|---|---|---|
| [`session-messages.md`](session-messages.md) | `chat_sessions`, `chat_messages` | The conversation and its ordered messages. Covers the UUID session key, message order and the cascading delete. |
| [`message-embeddings.md`](message-embeddings.md) | `chat_message_embeddings` | Message vectors, one row per message per model. Covers the composite key and the cascade. |

## The shape

Three tables in a chain under [`accounts`](../accounts/accounts.md). Each session belongs to
an account, `chat_messages` holds its contents, and `chat_message_embeddings` holds vectors
for those messages. Deleting any level deletes everything below it.

```
accounts
    └── chat_sessions                        ON DELETE CASCADE
            └── chat_messages                ON DELETE CASCADE
                    └── chat_message_embeddings   ON DELETE CASCADE
```

## Before using these

See [engine differences](../wiki/dialects/engine-differences.md) for the vector type, generated ids and SQLite foreign keys.
