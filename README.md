# Document Intelligence

## Overview

Document Intelligence is a document-question-answering API for financial documents. It accepts common office, spreadsheet, image, and PDF formats; extracts their text; indexes paragraph-sized chunks with dense and sparse embeddings; and answers questions from retrieved document context. It is intended to make uploaded financial material searchable while returning the retrieved chunks used as sources.

The service exposes a FastAPI HTTP API, delegates extraction and indexing to a Celery worker, stores original uploads in S3-compatible object storage, keeps document records and chunks in MongoDB, and searches vectors in Qdrant.

There is no user interface yet. A frontend is planned in `frontend/`.

## Documentation

| Document | Read it to |
| --- | --- |
| [Setup and deployment](docs/setup.md) | Install, configure and run the project, fix common problems, and see what deployment still needs |
| [Features](docs/features.md) | Learn what each feature does, where its code is and its limits |
| [Architecture](docs/architecture.md) | See the diagrams, where data is stored and which file does what |
| [How to change the project](docs/how-to-change.md) | Follow steps for adding a file type, AI model, endpoint or setting |
| [Decisions and known gaps](docs/decisions-and-gaps.md) | Understand past choices and what is missing |

Claude Code starts from [`CLAUDE.md`](CLAUDE.md). The coding rules are in [`.claude/rules/`](.claude/rules/).

## Key features

- Upload and asynchronously process `.txt`, `.csv`, `.xls`, `.xlsx`, `.pdf`, `.docx`, `.pptx`, and image files (`.png`, `.jpg`, `.jpeg`, `.tif`, `.tiff`, `.bmp`, `.webp`, `.gif`).
- Extract text and selected metadata from text, CSV, Excel, Word, and PowerPoint files. Excel, Word, and PowerPoint extraction includes worksheet/table/slide text where applicable.
- Analyze PDFs as native-text, image, or hybrid PDFs. Image PDFs are OCRed with OCRmyPDF; hybrid PDFs OCR only pages selected by the analyzer.
- OCR standalone images using Tesseract after grayscale conversion and enlargement; OCR details are retained in document metadata.
- Split extracted content on blank-line paragraph boundaries and persist chunks in MongoDB.
- Create dense `BAAI/bge-m3` embeddings plus sparse `Qdrant/bm25` embeddings, then use Qdrant reciprocal-rank-fusion hybrid retrieval. An optional CrossEncoder reranker refines results.
- Answer and stream retrieval-augmented questions through configured OpenAI or Gemini models. Non-streaming answers include retrieved source chunks and scores.
- Track document states (`QUEUED`, `PROCESSING`, `COMPLETED`, `FAILED`) and clean up MongoDB, Qdrant, and object-storage records when a document is deleted.

## Technology stack

| Component | Role |
| --- | --- |
| Python 3.14+ and `uv` | Application runtime and dependency management. |
| FastAPI + Uvicorn | HTTP API, OpenAPI documentation, and development server. |
| Celery + Redis | Background ingestion queue, result backend, and task state tracking. |
| MongoDB | Document records, extracted text/metadata, chunks, and seeded LLM-model configurations. |
| MinIO AIStor / S3 | Original uploaded-file storage through `boto3`. Any S3-compatible endpoint can be configured. |
| Qdrant | Dense and sparse vectors, hybrid retrieval, and document-scoped filtering. |
| Sentence Transformers, FastEmbed | Dense and sparse embedding generation; Sentence Transformers also provides the optional reranker. |
| PyMuPDF, OCRmyPDF, Tesseract, OpenCV, Pillow | PDF analysis/extraction and image/PDF OCR. |
| LangChain provider integrations | OpenAI and Gemini chat-model adapters. |

## Quick start

You need Git, uv, Docker, Tesseract and a MinIO license file. [Setup](docs/setup.md) has the download links and explains each step.

```bash
git clone https://github.com/yagnesh97/document-intelligence.git
cd document-intelligence
uv sync --all-groups
cp .env.example .env        # then fill in the values from the setup guide
docker compose up -d        # needs minio.license in this folder
```

Create the storage bucket, then run the API and the worker in separate terminals:

```bash
uv run uvicorn app.api.main:app --reload
```

```bash
uv run celery -A app.worker.celery:celery worker --loglevel=info --pool=solo
```

Open <http://127.0.0.1:8000/docs> to try the API.

## API usage

All paths below are relative to `http://127.0.0.1:8000`.

| Method and path | Purpose | Request |
| --- | --- | --- |
| `GET /health` | Check API and MongoDB availability. | None. |
| `POST /files` | Store one or more files and queue ingestion. | Multipart form field `files`; repeat it for multiple files. |
| `GET /files` | List documents. | Optional `page` (>=1, default `1`), `page_size` (1–100, default `20`), `status`. |
| `GET /files/{document_id}` | Get a document, extracted content, parser metadata, status, and error. | MongoDB ObjectId path parameter. |
| `DELETE /files/{document_id}` | Delete a document, its vectors, chunks, and original object. | MongoDB ObjectId path parameter. |
| `GET /search` | Retrieve relevant chunks. | Required `q`; optional `limit` (1–20, default `5`) and `document_id`. |
| `POST /chat` | Return a RAG answer and source chunks. | JSON with `question`, `model_id`, optional `document_id`, optional `limit`. |
| `POST /chat/stream` | Stream a RAG answer as server-sent events. | Same JSON body as `POST /chat`. |

### Upload and inspect a document

```bash
curl -X POST http://127.0.0.1:8000/files \
  -F 'files=@./statement.pdf;type=application/pdf'
```

The response has this shape; retain `document_id` to poll status or scope later requests:

```json
{
  "count": 1,
  "files": [
    {
      "document_id": "<mongo-object-id>",
      "task_id": "<celery-task-id>",
      "filename": "statement.pdf",
      "size": 12345,
      "status": "QUEUED"
    }
  ]
}
```

```bash
curl 'http://127.0.0.1:8000/files/<mongo-object-id>'
curl 'http://127.0.0.1:8000/files?page=1&page_size=20&status=COMPLETED'
```

`GET /files` returns `items`, `page`, `page_size`, and `total`. Each item includes `document_id`, filename, content type, size, status, creation time, and processing time. `GET /files/{document_id}` additionally includes `error`, extracted `content`, and `metadata`.

### Search

```bash
curl --get 'http://127.0.0.1:8000/search' \
  --data-urlencode 'q=What was the operating income?' \
  --data-urlencode 'limit=5' \
  --data-urlencode 'document_id=<mongo-object-id>'
```

The response contains the normalized `query` and `results`. A result contains `score`, `chunk_id`, `document_id`, `chunk_index`, `content`, and `metadata`; with reranking enabled, it also retains the initial score as `vector_score`. `metadata` is currently always empty.

### Ask a question

`model_id` is the MongoDB ObjectId of an enabled record in `llm_models`, not its seed name. The API seeds `gemini-primary` and `openai-primary` configurations at startup, but it does not expose a route for listing them. [Find the ID in the database](docs/setup.md#6-find-a-model-id-for-chat).

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H 'Content-Type: application/json' \
  -d '{
    "question": "Summarize the reported revenue.",
    "model_id": "<llm-model-object-id>",
    "document_id": "<mongo-object-id>",
    "limit": 5
  }'
```

The response has `answer` and `sources`. Each source has `document_id`, `chunk_id`, `chunk_index`, `score`, `content`, and `metadata`, which is currently always empty. If retrieval finds no chunks, chat returns a fixed no-relevant-information answer with an empty `sources` list.

For streaming, send the same body to `/chat/stream`. The endpoint returns `text/event-stream` records shaped as `data: {"token":"..."}` and finishes with `data: [DONE]`. A known problem, such as a missing key, is sent as `data: {"error":"..."}` instead. The stream does not include sources.

## Testing and code quality

```bash
./cmd.sh test     # all tests that need no live services
./cmd.sh check    # lint and formatting check
./cmd.sh format   # apply lint and formatting fixes
```

PDF tests need sample files and Tesseract. See [Run the tests](docs/setup.md#run-the-tests).

## Project structure

```text
app/
├── api/                 # FastAPI application, middleware, and routes
├── data/                # Seed LLM model configurations
├── db/                  # MongoDB client and startup seeding
├── models/              # Pydantic document, chunk, chat, and LLM models
├── prompts/             # RAG system prompt
├── services/            # Storage, ingestion, chunking, retrieval, and LLM services
│   ├── llm/             # Provider factory and OpenAI/Gemini adapters
│   └── parsers/         # Document parsers, PDF analysis, and OCR paths
└── worker/              # Celery configuration and ingestion task
docs/                    # Project documentation
scripts/                 # PDF fixture download and inspection helpers
tests/                   # Unit, API, worker, parser, and integration tests
docker-compose.yml       # Local Redis, AIStor, MongoDB, Qdrant, and Flower
cmd.sh                   # Start, worker, test, lint, and formatting wrapper
```

## Security

The API has no login, so don't expose it to a shared network or the internet as it is. Uploaded documents and extracted text can contain sensitive financial information. Chat sends the question and matching text to OpenAI or Google. See [Deployment](docs/setup.md#deployment).

## Contributing

1. Follow the [coding rules](.claude/rules/) and the matching [recipe](docs/how-to-change.md).
2. Add or update tests, then run `./cmd.sh check` and `./cmd.sh test`.
3. Update the affected document in the same pull request.

Do not commit credentials, `.env`, `minio.license` or generated caches.

## License

[MIT](LICENSE)
