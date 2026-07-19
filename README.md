# n8n-automation-library

A small set of production n8n workflows, exported and cleaned up for reference. These implement two recurring patterns behind the RAG/chat automation described in [`ai-ops-infrastructure`](https://github.com/myt-ml/ai-ops-infrastructure): document ingestion into a vector store, and a retrieval-augmented chat agent on top of it.

All credentials have been stripped — each workflow references credentials by generic placeholder (`YOUR_CREDENTIAL_ID`); you'll need to reconnect your own Google Drive / OpenAI / Pinecone / Postgres / OpenRouter accounts in n8n before importing.

## Workflows

| File | What it does |
|---|---|
| `google-drive-to-pinecone-rag-ingestion.json` | Watches a Google Drive folder, chunks new/updated documents, embeds them with OpenAI, and upserts into a Pinecone index. |
| `google-drive-to-pgvector-rag-ingestion.json` | Same ingestion pattern, targeting a self-hosted Postgres/pgvector store instead of Pinecone. |
| `pinecone-knowledge-base-ingestion.json` | Production ingestion pipeline feeding a live Pinecone knowledge-base namespace — the currently-active workflow behind one of the RAG demos. |
| `rag-chat-agent-pinecone-openrouter.json` | Chat-triggered agent (OpenRouter LLM + Postgres-backed conversation memory) that retrieves from a Pinecone vector store to answer questions grounded in the ingested documents. |

## Import

In n8n: **Workflows → Import from File**, pick a `.json` file, then reconnect the credentials it references.

## Note

This is a curated subset, not the full workflow history — picked for being distinct, real, and representative of the ingestion/retrieval pattern, with test scaffolding and one-off duplicates left out.
