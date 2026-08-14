# Upload -> Embed -> Search Sequence

This diagram follows the code path implemented in the React client and Express server:

1. Upload Excel and convert it into normalized JSON
2. Start an asynchronous embedding batch job and poll for completion
3. Submit a search request against the indexed MongoDB data

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as React Client
    participant API as Express API
    participant Uploads as uploads/
    participant Convert as Conversion Logic
    participant Data as src/data/*.json
    participant Jobs as In-Memory Job Tracker
    participant EmbedJob as Embedding Script
    participant Mistral as Mistral API
    participant Atlas as MongoDB Atlas
    participant Vector as Atlas Vector Index
    participant BM25 as Atlas BM25 Index

    User->>UI: Choose Excel file, sheet, and data type
    UI->>API: POST /api/upload-excel
    Note over UI,API: multipart form-data with file, sheetName, dataType
    API->>Uploads: Save uploaded Excel file
    API->>Convert: Map Excel columns and normalize rows
    Convert->>Data: Write converted-*.json or stories-*.json
    API-->>UI: Return success, output file, record count

    User->>UI: Open Embeddings & Store screen
    UI->>API: GET /api/files
    API->>Data: Read available JSON files
    API-->>UI: Return file list

    User->>UI: Select JSON files and start embedding job
    UI->>API: POST /api/create-embeddings-batch
    Note over UI,API: files, scriptName, jobType
    API->>Atlas: Validate database and target collection
    Atlas-->>API: Validation OK
    API->>Jobs: Create job record with in-progress status
    API-->>UI: Return jobId immediately

    API->>EmbedJob: Spawn node src/scripts/embeddings/* in background
    loop For each selected file or batch chunk
        EmbedJob->>Data: Read normalized JSON records
        EmbedJob->>Mistral: Generate embeddings for content
        Mistral-->>EmbedJob: Return embedding vectors and usage
        EmbedJob->>Atlas: Insert documents with embedding field
        EmbedJob->>Jobs: Update status, message, progress
    end
    EmbedJob->>Jobs: Mark job completed or failed

    loop Until job finishes
        UI->>API: GET /api/jobs/:jobId
        API->>Jobs: Read current job state
        Jobs-->>API: Progress, current message, results
        API-->>UI: Job status response
    end

    User->>UI: Enter query and submit search
    alt Vector search
        UI->>API: POST /api/search
        API->>Atlas: Validate vector index and collection has documents
        API->>Mistral: Generate query embedding
        Mistral-->>API: Return query vector
        API->>Vector: Execute $vectorSearch
        Vector->>Atlas: Resolve nearest matching documents
        Atlas-->>API: Return ranked records and scores
    else BM25 search
        UI->>API: POST /api/search/bm25
        API->>Atlas: Validate BM25 index
        API->>BM25: Execute $search text query
        BM25->>Atlas: Resolve keyword matches
        Atlas-->>API: Return ranked records and scores
    else Hybrid search
        UI->>API: POST /api/search/hybrid
        API->>Atlas: Validate vector and BM25 indexes
        API->>Mistral: Generate query embedding
        Mistral-->>API: Return query vector
        API->>Vector: Run semantic branch
        API->>BM25: Run keyword branch
        Vector-->>API: Vector candidates
        BM25-->>API: BM25 candidates
        API->>API: Fuse and weight both result sets
    end

    API-->>UI: Return results, scores, filters, timing, cost metadata
    UI-->>User: Show retrieved test cases or user stories
```

## Key Behaviors

- Upload and conversion are synchronous from the client perspective: the UI waits for the generated JSON response.
- Embedding generation is asynchronous: the server creates a job record, starts a background script, and the UI polls for progress.
- Search is online and request-time driven: vector and hybrid modes create a fresh query embedding with Mistral, while BM25 uses Atlas Search text retrieval.
- The stored collection in MongoDB Atlas is the handoff point between ingestion and retrieval.
