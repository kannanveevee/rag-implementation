# Architecture — rag-mongo-demo-v8

## Overview

Full-stack RAG (Retrieval-Augmented Generation) application that ingests Excel files, generates vector embeddings via Mistral AI, stores them in MongoDB Atlas, and retrieves results through vector, BM25, hybrid, and reranked search pipelines.

---

## System Layers

```
┌─────────────────────────────────────────────────┐
│              React Client (port 3000)           │
│  MUI shell · ConvertToJson · EmbeddingsStore    │
│  QuerySearch · BM25Search · HybridSearch        │
│  RerankingSearch · QueryPreprocessing           │
│  SummarizationDedup · PromptSchemaManager       │
│  Settings (reads/writes .env via API)           │
└────────────────────┬────────────────────────────┘
                     │ HTTP (axios → localhost:3001)
┌────────────────────▼────────────────────────────┐
│             Express Server (port 3001)          │
│  server/index.js · REST endpoints · job tracker │
│  In-memory job map (1-hour TTL)                 │
│  Spawns Node child-processes for bulk jobs      │
└──────┬─────────────────────┬────────────────────┘
       │                     │
       ▼                     ▼
┌─────────────┐    ┌─────────────────────────────┐
│  Mistral AI │    │       MongoDB Atlas          │
│  mistral-   │    │  DB: db_stories_tests        │
│  embed      │    │  Collection: test_cases      │
│  (1024-dim) │    │  Collection: user_stories    │
└─────────────┘    │  Index: vector_index_test_   │
                   │    cases  (cosine, 1024-dim) │
       ▼           │  Index: bm25_search          │
┌─────────────┐    │    (lucene.standard)         │
│   Groq AI   │    │  Index: vector_index_user_   │
│  llama-3.2  │    │    story  (cosine, 1024-dim) │
│  llama-3.3  │    └─────────────────────────────┘
│  (rerank +  │
│  summarize) │
└─────────────┘
```

---

## Data Flow

### 1 — Ingest
```
Excel file (.xlsx)
  └─► POST /api/upload-excel
        └─► server spawns Node child-process
              running excel-to-json.js or
              excel-to-userstories.js
                └─► src/data/converted-<ts>.json
                      or stories-<ts>.json
```

### 2 — Embed
```
src/data/<file>.json
  └─► POST /api/create-embeddings  (background job)
        └─► generateBatchEmbeddings()
              └─► Mistral API  →  1024-dim vector
                    └─► MongoDB upsert into
                          test_cases or user_stories
```

### 3 — Retrieve (four modes)

| Mode | Endpoint | Index used |
|------|----------|------------|
| Vector | `/api/search` | `vector_index_test_cases` |
| BM25 | `/api/bm25-search` | `bm25_search` |
| Hybrid | `/api/hybrid-search` | both indexes, RRF fusion |
| Rerank | `/api/rerank-search` | both indexes + Groq LLM |

### 4 — Post-process
- **Query Preprocessing** — `/api/preprocess-query` — normalizer, abbreviation mapper, synonym expander (`src/scripts/query-preprocessing/`)
- **Summarization / Dedup** — `/api/summarize` & `/api/deduplicate` — Groq `llama-3.3-70b-versatile`
- **Prompt Schema Manager** — `/api/prompt-schema` — prompt template orchestration

---

## Key Source Files

| Path | Purpose |
|------|---------|
| `server/index.js` | Single Express server, all REST endpoints |
| `src/scripts/utilities/mistralEmbedding.js` | Mistral API wrapper (batch + retry) |
| `src/scripts/utilities/groqClient.js` | Groq rerank + summarize |
| `src/scripts/query-preprocessing/queryPreprocessor.js` | Query normalization pipeline |
| `src/scripts/data-conversion/excel-to-json.js` | Excel → test-cases JSON |
| `src/scripts/data-conversion/excel-to-userstories.js` | Excel → user-stories JSON |
| `src/config/testcases-vector-index.json` | Atlas vector index definition |
| `src/config/testcases-bm25-index.json` | Atlas BM25 index definition |
| `src/config/user-stories-vector-index.json` | Atlas vector index (user stories) |
| `client/src/App.js` | React navigation shell (MUI Drawer) |
| `client/src/components/settings/Settings.js` | UI to manage `.env` values at runtime |

---

## Environment Variables

All required variables are declared in `.env.example` at the project root.

| Variable | Purpose | Example |
|----------|---------|---------|
| `MONGODB_URI` | Atlas connection string | `mongodb+srv://user:pass@cluster.mongodb.net/` |
| `DB_NAME` | Database name | `db_stories_tests` |
| `COLLECTION_NAME` | Test-cases collection | `test_cases` |
| `VECTOR_INDEX_NAME` | Vector index name | `vector_index_test_cases` |
| `BM25_INDEX_NAME` | BM25 index name | `bm25_search` |
| `USER_STORIES_COLLECTION_NAME` | User-stories collection | `user_stories` |
| `USER_STORIES_VECTOR_INDEX_NAME` | User-stories vector index | `vector_index_user_story` |
| `MISTRAL_API_KEY` | Mistral AI API key | — |
| `MISTRAL_EMBEDDING_MODEL` | Embedding model | `mistral-embed` |
| `GROQ_API_KEY` | Groq AI API key | — |
| `GROQ_RERANK_MODEL` | Rerank model | `llama-3.2-3b-preview` |
| `GROQ_SUMMARIZATION_MODEL` | Summarization model | `llama-3.3-70b-versatile` |

---

## MongoDB Atlas Index Schemas

### Vector index — test_cases
- Field `embedding`: vector, 1024 dimensions, cosine similarity
- Filter fields: `id`, `module`, `title`, `description`, `steps`, `expectedResults`

### BM25 index — test_cases
- Analyzer: `lucene.standard` on `module`, `title`, `description`, `steps`, `expectedResults`, `preRequisites`
- Keyword analyzer on `id`, `automationManual`, `priority`, `risk`, `type`

### Vector index — user_stories
- Field `embedding`: vector, 1024 dimensions, cosine similarity
- Filter fields: `jiraMetadata.projectKey`, `status.name`, `priority.name`, `assignee.displayName`, `components`, `labels`, `fixVersions`

---

## Port Map

| Service | Port |
|---------|------|
| Express API | 3001 |
| React dev server | 3000 (CRA default) |

The React client proxies or calls `http://localhost:3001/api` directly via `axios`.
