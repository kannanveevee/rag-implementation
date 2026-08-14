# Simple Flow Diagram

This is a simplified view of the main RAG-MONGO-DEMO-V8 workflow.

```mermaid
flowchart LR
    U[User]
    C[React Client]
    S[Express Server]
    J[Convert Excel to JSON]
    D[src/data JSON files]
    E[Create Embeddings]
    M[Mistral API]
    DB[MongoDB Atlas]
    Q[Search Query]
    R[Results]

    U --> C
    C --> S
    S --> J
    J --> D
    D --> E
    E --> M
    E --> DB
    C --> Q
    Q --> S
    S --> M
    S --> DB
    DB --> R
    R --> C
    C --> U
```

## Meaning

- The user works through the React client.
- The server converts uploaded Excel files into JSON.
- JSON data is embedded using Mistral and stored in MongoDB Atlas.
- When the user searches, the server queries MongoDB and returns matching results to the client.
