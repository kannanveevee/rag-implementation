# Developer Setup — rag-mongo-demo-v8

Everything needed to run this project on a new machine from scratch.

---

## Prerequisites

| Tool | Minimum version | Check |
|------|----------------|-------|
| Node.js | 18.x LTS | `node --version` |
| npm | 9.x | `npm --version` |
| Git | any | `git --version` |

No Docker, no global CLI tools, no build chains beyond Node/npm.

---

## External Accounts Required

You must obtain API keys from two services before the app will work:

1. **Mistral AI** — <https://console.mistral.ai/>  
   - Create an account and generate an API key.  
   - The free tier provides access to `mistral-embed` (the only model this project uses for embeddings).

2. **Groq AI** — <https://console.groq.com/>  
   - Create an account and generate an API key.  
   - Models used: `llama-3.2-3b-preview` (reranking) and `llama-3.3-70b-versatile` (summarization).  
   - Both are available on the free tier.

3. **MongoDB Atlas** — <https://cloud.mongodb.com/>  
   - Create a free M0 cluster.  
   - Create a database user with read/write access.  
   - Whitelist your IP address (Network Access → Add IP).  
   - Copy the connection string (Driver: Node.js 5.5+).

---

## 1 — Clone and Install

```bash
git clone <repo-url>
cd rag-mongo-demo-v8

# Installs root dependencies AND client dependencies (postinstall hook)
npm install
```

---

## 2 — Configure Environment

```bash
cp .env.example .env
```

Open `.env` and fill in every value:

```
MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>.mongodb.net/?appName=rag-pipeline"

DB_NAME="db_stories_tests"

COLLECTION_NAME="test_cases"
VECTOR_INDEX_NAME="vector_index_test_cases"
BM25_INDEX_NAME="bm25_search"

USER_STORIES_COLLECTION_NAME="user_stories"
USER_STORIES_VECTOR_INDEX_NAME="vector_index_user_story"

MISTRAL_API_KEY="<your-mistral-api-key>"
MISTRAL_EMBEDDING_MODEL="mistral-embed"

GROQ_API_KEY="<your-groq-api-key>"
GROQ_RERANK_MODEL="llama-3.2-3b-preview"
GROQ_SUMMARIZATION_MODEL="llama-3.3-70b-versatile"
```

> The Settings page in the UI (`/settings`) can also read and write these values at runtime without restarting the server.

---

## 3 — Create MongoDB Atlas Search Indexes

The app requires two search indexes on the `test_cases` collection and one on `user_stories`. Atlas does not create them automatically.

### In the Atlas UI

1. Go to your cluster → **Browse Collections** → select the database and collection.  
2. Click **Search Indexes** → **Create Search Index** → **JSON Editor**.  
3. Paste the JSON from the files below and save.

| Index name | Collection | Config file |
|------------|------------|-------------|
| `vector_index_test_cases` | `test_cases` | `src/config/testcases-vector-index.json` |
| `bm25_search` | `test_cases` | `src/config/testcases-bm25-index.json` |
| `vector_index_user_story` | `user_stories` | `src/config/user-stories-vector-index.json` |

Wait for each index to reach **Active** status before running searches.

---

## 4 — Start the Application

```bash
npm run dev
```

This starts both servers concurrently:

| Server | URL |
|--------|-----|
| Express API | http://localhost:3001 |
| React client | http://localhost:3000 |

Open http://localhost:3000 in your browser.

---

## 5 — Load Data (First Run)

Follow these steps in the UI:

### Step A — Convert Excel to JSON
1. Navigate to **Convert to JSON**.  
2. Select data type: **Test Cases** or **User Stories**.  
3. Upload your `.xlsx` file.  
4. The converted JSON is saved to `src/data/`.

Excel column expectations for **Test Cases**: `Module`, `Test ID`, `Pre-Requisites`, `Test Title`, `Test Case Description`, `Test Steps`, `Expected Results`, `Automation/Manual`, `Priority`, `Created By`, `Created Date`.

### Step B — Create Embeddings
1. Navigate to **Embeddings Store**.  
2. Select the JSON file produced in Step A.  
3. Click **Create Embeddings**.  
4. A background job starts — progress is shown in the UI. Each document is embedded via Mistral AI and upserted into MongoDB.

### Step C — Search
Once embeddings are stored and Atlas indexes are Active, all four search modes work:

| UI Page | Search type |
|---------|------------|
| Vector Search | Semantic / nearest-neighbor |
| BM25 Search | Full-text keyword |
| Hybrid Search | BM25 + Vector with RRF fusion |
| Reranking Search | Hybrid results re-scored by Groq LLM |

---

## Available npm Scripts

Run from the project root:

| Script | What it does |
|--------|-------------|
| `npm run dev` | Start Express + React concurrently |
| `npm run server` | Start Express only (`server/index.js`) |
| `npm run client` | Start React dev server only |
| `npm run build` | Build React for production (`client/build/`) |

---

## Project Structure (key paths)

```
.env                          ← your local secrets (never commit)
.env.example                  ← template, safe to commit
server/index.js               ← Express API server (single file)
client/src/
  App.js                      ← React shell and navigation
  components/
    data/       ConvertToJson.js  EmbeddingsStore.js
    search/     QuerySearch.js  BM25Search.js  HybridSearch.js  RerankingSearch.js
    processing/ QueryPreprocessing.js  SummarizationDedup.js  PromptSchemaManager.js
    settings/   Settings.js
src/
  config/       ← Atlas index JSON definitions
  data/         ← converted JSON files land here
  scripts/
    utilities/  mistralEmbedding.js  groqClient.js
    query-preprocessing/  normalizer, synonym expander, abbreviation mapper
    data-conversion/      excel-to-json.js  excel-to-userstories.js
    search/               standalone search scripts for CLI testing
```

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `MISTRAL_API_KEY is required` | Missing env var | Check `.env` exists in project root |
| `Collection 'test_cases' not found` | Collection doesn't exist yet | Upload and embed data first |
| `Search index 'bm25_search' not found` | Index not created in Atlas | Follow Step 3 above |
| `MongoServerError: bad auth` | Wrong URI or user/password | Regenerate Atlas database user credentials |
| Port 3001 already in use | Another process on the port | `npx kill-port 3001` or change `PORT` in `.env` |
| React client cannot reach API | Server not running | Run `npm run dev` (not just `npm run client`) |
