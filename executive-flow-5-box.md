# Executive 5-Box Flow

This is the simplified business-level view of the workspace flow, reduced to five stages.

```mermaid
flowchart LR
    A[1. Upload Source Data\nExcel test cases or user stories]
    B[2. Convert to Structured JSON\nNormalize input into searchable records]
    C[3. Generate Embeddings and Store\nCreate vectors and save in MongoDB Atlas]
    D[4. Search and Rank\nRun vector, BM25, or hybrid retrieval]
    E[5. Return Actionable Results\nShow matched cases, stories, or summaries]

    A --> B
    B --> C
    C --> D
    D --> E
```

## Executive Summary

- Raw business content is uploaded from Excel.
- The system converts it into a consistent JSON structure.
- AI embeddings and MongoDB indexing make the content retrievable.
- Search combines semantic and keyword retrieval when needed.
- The output is a ranked result set that can also support summarization or downstream prompt workflows.

## Box Meaning

- Box 1 is the ingestion entry point.
- Box 2 is the data preparation step.
- Box 3 is the indexing and storage layer.
- Box 4 is the retrieval and ranking layer.
- Box 5 is the user-facing outcome.
