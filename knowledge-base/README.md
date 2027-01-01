# Knowledge Base

Table structures for retrieval-augmented generation: versioned source text stored apart
from the vectors generated from it, at two scopes — knowledge shared by every user, and
knowledge belonging to one account.

Both sets reference [`accounts`](../accounts/accounts.md), so create that first.

## Templates

| Template | Tables | What it covers |
|---|---|---|
| [`global-knowledge.md`](global-knowledge.md) | `knowledge_contents`, `knowledge_embeddings` | Shared knowledge, versioned, with one vector per embedding model. The content/embedding split and the composite key are explained here. |
| [`personal-knowledge.md`](personal-knowledge.md) | `personal_knowledge_contents`, `personal_knowledge_embeddings` | The same design scoped to a single account. Read the global template first — this one inherits its reasoning rather than repeating it. |

## Before using these

See [engine differences](../wiki/dialects/engine-differences.md) for the vector type and SQLite foreign keys.
