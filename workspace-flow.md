# RAG-MONGO-DEMO-V8 Workspace Flow

This diagram explains how the workspace is organized around four main flows:

1. Data ingestion from Excel or release/user-story sources
2. Embedding generation and storage in MongoDB Atlas
3. Retrieval across vector, BM25, hybrid, and rerank pipelines
4. AI-assisted post-processing such as preprocessing, deduplication, summarization, and prompt-driven generation

```mermaid
flowchart TB
    U[User]

    subgraph C[Client App - client/src]
        APP[App.js navigation shell]
        CONV[ConvertToJson.js\nUpload Excel -> convert JSON]
        EMB[EmbeddingsStore.js\nSelect JSON -> start background embedding job]
        PRE[QueryPreprocessing.js\nNormalize, abbreviations, synonyms]
        VS[QuerySearch.js\nVector search UI]
        BM[BM25Search.js\nKeyword search UI]
        HY[HybridSearch.js\nBM25 + Vector fusion UI]
        RR[RerankingSearch.js\nGroq rerank UI]
        SD[SummarizationDedup.js\nDeduplicate + summarize UI]
        PS[PromptSchemaManager.js\nPrompt/schema orchestration + eval hook]
        SET[Settings.js\nRead/write .env through API]
    end

    subgraph S[Express API - server/index.js]
        API[REST endpoints + job tracker]
        UP[/api/upload-excel]
        FILES[/api/files]
        JOBS[/api/jobs/*]
        ENV[/api/env]
        META[/api/metadata/distinct]
        PREP[/api/search/preprocess\n/api/search/analyze]
        VEC[/api/search]
        BM25[/api/search/bm25]
        HYB[/api/search/hybrid]
        RER[/api/search/rerank]
        DEDUP[/api/search/deduplicate]
        SUM[/api/search/summarize]
        PROMPT[/api/test-prompt\n/api/testcases/latest-id]
    end

    subgraph D[Workspace Data + Scripts]
        XLS[uploads/\nuser-uploaded Excel files]
        DATA[src/data/*.json\nconverted test cases or stories]
        REL[releases/1.21.2/stories/*.txt\nreference release stories]
        CONV_S[src/scripts/data-conversion/*\nexcel-to-json, excel-to-userstories, fetch-jira-stories]
        EMB_S[src/scripts/embeddings/*\nbatch embedding creators]
        PRE_S[src/scripts/query-preprocessing/*\nnormalizer, abbreviation mapper, synonym expander]
        SEARCH_S[src/scripts/search/*\nCLI/analysis search helpers]
        UTIL[src/scripts/utilities/*\nmistralEmbedding, groqClient]
    end

    subgraph X[External Services]
        MIS[Mistral Embedding API]
        GR[Groq LLM API]
        EVAL[Local eval service\nhttp://localhost:8000/eval]
    end

    subgraph M[MongoDB Atlas]
        COLL[(Primary collection\nJSON docs + embeddings)]
        US_COLL[(User stories collection)]
        VIDX[[Vector index]]
        BIDX[[BM25 / Atlas Search index]]
    end

    U --> APP
    APP --> CONV
    APP --> EMB
    APP --> PRE
    APP --> VS
    APP --> BM
    APP --> HY
    APP --> RR
    APP --> SD
    APP --> PS
    APP --> SET

    CONV -->|multipart upload| UP
    UP --> XLS
    UP --> CONV_S
    CONV_S --> DATA

    EMB -->|list available JSON files| FILES
    FILES --> DATA
    EMB -->|start embedding batch| JOBS
    JOBS --> EMB_S
    EMB_S -->|read source JSON| DATA
    EMB_S -->|generate vectors| MIS
    EMB_S -->|insert docs + embeddings| COLL
    EMB_S -->|insert story embeddings| US_COLL

    PRE --> PREP
    PREP --> PRE_S

    VS --> VEC
    VEC -->|query embedding| MIS
    VEC --> VIDX
    VIDX --> COLL

    BM --> BM25
    BM25 --> BIDX
    BIDX --> COLL

    HY --> HYB
    HYB -->|vector branch| MIS
    HYB -->|vector merge| VIDX
    HYB -->|keyword branch| BIDX
    VIDX --> HYB
    BIDX --> HYB
    HYB --> COLL

    RR --> RER
    RER -->|retrieve candidate set| HYB
    RER -->|LLM rerank| GR

    SD --> DEDUP
    SD --> SUM
    SUM --> GR

    PS --> PREP
    PS --> HYB
    PS --> RER
    PS --> DEDUP
    PS --> SUM
    PS --> PROMPT
    PS --> EVAL
    PROMPT --> GR

    VS --> META
    BM --> META
    HY --> META
    RR --> META
    META --> COLL

    SET --> ENV

    REL -. reference content .-> DATA
    SEARCH_S -. offline analysis scripts .-> COLL
    UTIL -. shared helpers .-> API
```

## How to read it

- Left to right in each stage is the normal runtime direction: UI -> API -> scripts/utilities -> database or AI service.
- `uploads/` is temporary raw input, while `src/data/` is the normalized JSON layer used by embedding jobs.
- MongoDB Atlas is the retrieval center: documents are stored there once embeddings are created, and Atlas Search indexes drive vector and BM25 search.
- Mistral is used for embedding generation; Groq is used for reranking, summarization, and prompt-based generation.
- `src/scripts/search/` mainly supports offline experimentation and comparison, while `server/index.js` is the online runtime path used by the React app.

## Core Runtime Paths

### 1. Ingestion path

`ConvertToJson` -> `/api/upload-excel` -> conversion scripts -> `src/data/*.json`

### 2. Indexing path

`EmbeddingsStore` -> `/api/create-embeddings-batch` -> embedding scripts -> Mistral -> MongoDB Atlas collections

### 3. Retrieval path

Search UIs -> Express endpoints -> Vector index and/or BM25 index -> scored results -> optional Groq rerank

### 4. RAG enhancement path

Query preprocessing -> retrieval -> deduplication -> summarization -> prompt/schema-guided generation
