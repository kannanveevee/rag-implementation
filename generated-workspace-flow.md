# Generated Workspace Flow

This flow chart is based on the current workspace structure and the main runtime paths in the React client, Express server, data scripts, and MongoDB-backed retrieval pipeline.

```mermaid
flowchart LR
    User[User]

    subgraph Client[Client React App]
        AppShell[client/src/App.js]
        Convert[ConvertToJson]
        EmbedUI[EmbeddingsStore]
        PreUI[QueryPreprocessing]
        VectorUI[QuerySearch]
        BM25UI[BM25Search]
        HybridUI[HybridSearch]
        RerankUI[RerankingSearch]
        SummaryUI[SummarizationDedup]
        PromptUI[PromptSchemaManager]
        SettingsUI[Settings]
    end

    subgraph Server[Express API server/index.js]
        UploadAPI[/api/upload-excel]
        FilesAPI[/api/files]
        JobsAPI[/api/create-embeddings-batch\n/api/jobs/*]
        MetaAPI[/api/metadata/distinct]
        PrepAPI[/api/search/preprocess\n/api/search/analyze]
        SearchAPI[/api/search]
        BM25API[/api/search/bm25]
        HybridAPI[/api/search/hybrid]
        RerankAPI[/api/search/rerank]
        DedupAPI[/api/search/deduplicate]
        SummaryAPI[/api/search/summarize]
        PromptAPI[/api/test-prompt]
        EnvAPI[/api/env]
    end

    subgraph Workspace[Workspace Data and Scripts]
        Uploads[uploads/*.xlsx]
        DataFiles[src/data/*.json]
        ConvertScripts[src/scripts/data-conversion/*]
        EmbeddingScripts[src/scripts/embeddings/*]
        PreprocessScripts[src/scripts/query-preprocessing/*]
        SearchScripts[src/scripts/search/*]
        Utilities[src/scripts/utilities/*]
    end

    subgraph Storage[MongoDB Atlas]
        Collection[(Documents Collection)]
        StoryCollection[(User Stories Collection)]
        VectorIndex[[Vector Search Index]]
        TextIndex[[BM25 Search Index]]
    end

    subgraph AI[External AI Services]
        Mistral[Mistral Embeddings]
        Groq[Groq LLM]
    end

    User --> AppShell
    AppShell --> Convert
    AppShell --> EmbedUI
    AppShell --> PreUI
    AppShell --> VectorUI
    AppShell --> BM25UI
    AppShell --> HybridUI
    AppShell --> RerankUI
    AppShell --> SummaryUI
    AppShell --> PromptUI
    AppShell --> SettingsUI

    Convert --> UploadAPI
    UploadAPI --> Uploads
    UploadAPI --> ConvertScripts
    ConvertScripts --> DataFiles

    EmbedUI --> FilesAPI
    FilesAPI --> DataFiles
    EmbedUI --> JobsAPI
    JobsAPI --> EmbeddingScripts
    EmbeddingScripts --> DataFiles
    EmbeddingScripts --> Mistral
    EmbeddingScripts --> Collection
    EmbeddingScripts --> StoryCollection

    PreUI --> PrepAPI
    PrepAPI --> PreprocessScripts

    VectorUI --> SearchAPI
    SearchAPI --> Mistral
    SearchAPI --> VectorIndex
    VectorIndex --> Collection

    BM25UI --> BM25API
    BM25API --> TextIndex
    TextIndex --> Collection

    HybridUI --> MetaAPI
    HybridUI --> HybridAPI
    HybridAPI --> Mistral
    HybridAPI --> VectorIndex
    HybridAPI --> TextIndex
    HybridAPI --> Collection

    RerankUI --> MetaAPI
    RerankUI --> RerankAPI
    RerankAPI --> HybridAPI
    RerankAPI --> Groq

    SummaryUI --> DedupAPI
    SummaryUI --> SummaryAPI
    SummaryAPI --> Groq

    PromptUI --> PrepAPI
    PromptUI --> HybridAPI
    PromptUI --> RerankAPI
    PromptUI --> DedupAPI
    PromptUI --> SummaryAPI
    PromptUI --> PromptAPI
    PromptAPI --> Groq

    SettingsUI --> EnvAPI

    SearchScripts -. offline analysis helpers .-> Collection
    Utilities -. shared server helpers .-> Server
```

## Runtime Summary

- Ingestion starts with Excel upload, then conversion scripts produce normalized JSON files in `src/data`.
- Embedding batch jobs read those JSON files, call Mistral for vectors, and write documents plus embeddings into MongoDB Atlas.
- Retrieval is split into vector, BM25, and hybrid search APIs, with optional Groq-based reranking and summarization.
- The client acts as a control surface for each stage, while `server/index.js` orchestrates the operational flow.