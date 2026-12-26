# Architecture

The API stores each upload and returns at once; a separate worker reads and indexes the file. Questions are answered from the indexed text by OpenAI or Gemini.

- [System overview](#system-overview)
- [Upload flow](#upload-flow)
- [Question sequence](#question-sequence)
- [Where data lives](#where-data-lives)
- [Stored fields](#stored-fields)
- [Document status](#document-status)
- [Code map](#code-map)

## System overview

```mermaid
flowchart LR
    Client([Client]) --> API[API<br/>FastAPI]
    API --> Mongo[(MongoDB<br/>records, text)]
    API --> S3[(S3 / MinIO<br/>original files)]
    API -->|queue a file| Redis[(Redis)]
    API -->|find text| Qdrant[(Qdrant<br/>search index)]
    API -->|ask| LLM[OpenAI or Gemini]
    Redis --> Worker[Worker<br/>Celery]
    Worker --> S3
    Worker --> Mongo
    Worker --> Qdrant
```

The API and the worker are two processes running the same code. Both load the embedding models into memory. Only the API uses the reranker and the AI providers.

## Upload flow

```mermaid
flowchart TD
    A[POST /files] --> B{Count, type and<br/>size allowed?}
    B -->|No| C[400: nothing is stored]
    B -->|Yes| D[Create record: QUEUED]
    D --> E[Store original in S3]
    E --> F[Queue document ID and reply 201]
    F -.->|worker picks it up| G[Set PROCESSING]
    G --> H{File type}
    H -->|Text, CSV, Office| I[Read text directly]
    H -->|Image| J[OCR]
    H -->|PDF| K{Page analysis}
    K -->|All text| I
    K -->|All scanned| J
    K -->|Mixed| L[OCR only the pages that need it]
    I --> M[Split at blank lines]
    J --> M
    L --> M
    M --> N[Save chunks in MongoDB]
    N --> O[Create dense and sparse embeddings]
    O --> P[Index in Qdrant]
    P --> Q[Save text and metadata, set COMPLETED]
    G -.->|any error| R[Set FAILED and save the error]
    R -.->|up to 3 retries| G
```

- A **chunk** is one piece of text that can be found by search.
- A **dense** embedding captures meaning. A **sparse** one captures exact words. Using both is called hybrid search.
- A PDF page needs OCR when it has images but no text, or fewer than 80 characters of text with images covering at least half the page. The limits are in `app/services/parsers/pdf/analyzer.py`.
- Scanned PDFs are read by OCRmyPDF; pages in mixed PDFs are read by PyMuPDF. Both use Tesseract.
- A PDF with no text and no images is rejected.

## Question sequence

```mermaid
sequenceDiagram
    actor Client
    participant API
    participant Mongo as MongoDB
    participant Search as Search service
    participant Qdrant
    participant LLM as OpenAI or Gemini
    Client->>API: POST /chat (question, model_id)
    API->>Mongo: Load the AI model settings
    Mongo-->>API: Provider, model, limits
    API->>Search: Find relevant text
    Search->>Search: Embed the question (dense and sparse)
    Search->>Qdrant: Hybrid search
    Qdrant-->>Search: Matching chunks
    Search->>Search: Rerank and keep the best
    Search-->>API: Top chunks
    alt Nothing found
        API-->>Client: Fixed "no relevant information" answer
    else Chunks found
        API->>LLM: System prompt, chunks and question
        LLM-->>API: Answer
        API-->>Client: Answer and sources
    end
```

`POST /chat/stream` follows the same steps but sends the answer piece by piece and leaves out the sources. `GET /search` stops after the reranking step.

Reranking is on by default and can be turned off with `RERANKER_ENABLED`.

## Where data lives

| Store | What it holds | Written by |
| --- | --- | --- |
| MongoDB `documents` | File details, status, error, full text, parser metadata | API and worker |
| MongoDB `document_chunks` | One record per chunk | Worker |
| MongoDB `llm_models` | AI model settings, added at API startup from `app/data/llm_models.json` | API |
| S3 / MinIO | Original file at `uploads/<document_id>/original` | API |
| Qdrant `document_chunks` | Both embeddings plus a copy of the chunk text | Worker |
| Redis | Task queue (database 0) and task results (database 1) | API and worker |

The document ID links all of them. Deleting a document removes it from Qdrant, then the chunks, the original file and finally the record.

## Stored fields

| Record | Fields |
| --- | --- |
| Document | `filename`, `object_key`, `content_type`, `size`, `status`, `created_at`, `processed_at`, `error`, `content`, `metadata` |
| Chunk | `document_id`, `chunk_index`, `content`, `created_at`, `metadata` |
| AI model | `name`, `provider`, `model`, `credential_ref`, `enabled`, generation settings and descriptive details |
| Qdrant point | Both embeddings, `chunk_id`, `document_id`, `chunk_index`, `content`, `metadata` |

`credential_ref` is the name of the setting that holds the key, never the key itself. The definitions are in `app/models/`; the Qdrant point is built in `app/services/vectors.py`.

## Document status

| Status | Meaning |
| --- | --- |
| `QUEUED` | Record created; waiting for the worker |
| `PROCESSING` | The worker is reading or indexing it |
| `COMPLETED` | Ready for search and chat |
| `FAILED` | An attempt failed; `error` has the reason. It returns to `PROCESSING` if a retry starts |

`UPLOADED` also exists in the code as a default, but the upload flow never saves it.

## Code map

| Folder or file | Responsibility |
| --- | --- |
| `app/config.py` | All settings except the Redis address |
| `app/api/main.py` | Startup, allowed browser origins, health check |
| `app/api/middleware.py` | Request ID, timing and security headers |
| `app/api/routes/` | Endpoints: `files.py`, `search.py`, `chat.py` |
| `app/models/` | Data shapes for documents, chunks, chat and AI models |
| `app/db/mongodb.py` | Connection, indexes and AI model seeding |
| `app/prompts/prompts.json` | System prompt for answers |
| `app/services/ingestion.py` | Create record, store file, queue task |
| `app/services/documents.py`, `chunks.py` | MongoDB reads and writes |
| `app/services/documents_delete.py` | Delete a document everywhere |
| `app/services/storage.py` | S3 upload, download and delete |
| `app/services/parsers/` | Turn each file type into text |
| `app/services/chunking.py` | Split text into chunks |
| `app/services/embeddings.py`, `reranker.py` | Local models |
| `app/services/vectors.py` | Qdrant collection, indexing and queries |
| `app/services/search.py` | Embed, query and rerank |
| `app/services/llm/rag_service.py` | Build the prompt and get the answer |
| `app/services/llm/providers/` | OpenAI and Gemini connections |
| `app/worker/tasks/ingestion.py` | The processing steps, in order |

Routes call services, and services never depend on HTTP. The worker calls the same services.
