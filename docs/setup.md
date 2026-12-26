# Setup and deployment

How to run the project on your own computer, and what is still missing before it can be deployed safely.

- [What you need](#what-you-need)
- [Set up step by step](#set-up-step-by-step)
- [Local addresses](#local-addresses)
- [Settings](#settings)
- [Run the tests](#run-the-tests)
- [Everyday commands](#everyday-commands)
- [Common problems](#common-problems)
- [Deployment](#deployment)

## What you need

| Tool | Why | Get it |
| --- | --- | --- |
| Git | Download the code | [git-scm.com](https://git-scm.com/downloads) |
| uv | Installs Python 3.14 and all packages | [Install uv](https://docs.astral.sh/uv/getting-started/installation/) |
| Docker with Compose | Runs the databases, queue and file storage | [Get Docker](https://docs.docker.com/get-started/get-docker/) |
| Tesseract | Reads text in scans and images | [Install Tesseract](https://tesseract-ocr.github.io/tessdoc/Installation.html) |
| MinIO AIStor license file | The bundled file storage needs it to start | [Get a license](https://docs.min.io/aistor/installation/container/install/) (a free tier is available) |
| OpenAI or Gemini key | Needed for chat only | [OpenAI](https://platform.openai.com/api-keys) or [Gemini](https://aistudio.google.com/apikey) |

Quick Tesseract install:

- **Ubuntu or Debian:** `sudo apt-get install tesseract-ocr`
- **macOS:** `brew install tesseract`
- **Windows:** `winget install -e --id tesseract-ocr.tesseract`

Tesseract must be on your `PATH`. Scanned PDFs also use OCRmyPDF, which uv installs. Its [installation guide](https://ocrmypdf.readthedocs.io/en/latest/installation.html) covers optional extras.

`cmd.sh` is a Bash script. On Windows, run it in Git Bash or WSL, or use the full commands shown below.

## Set up step by step

### 1. Get the code

```bash
git clone https://github.com/yagnesh97/document-intelligence.git
cd document-intelligence
uv sync --all-groups
cp .env.example .env
```

### 2. Fill in `.env`

These values match the bundled Docker services. They are for local use only.

```dotenv
MONGODB_URI=mongodb://admin:admin@localhost:27017/?authSource=admin
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
```

Add `OPENAI_API_KEY` or `GEMINI_API_KEY` to use chat. The `MONGODB_URI` in `.env.example` has no login, so it doesn't work with the bundled database.

### 3. Start the services

Save your MinIO license as `minio.license` in the project folder **before** this step. Git ignores that file.

```bash
docker compose up -d
```

### 4. Create the storage bucket

Open <http://localhost:9001>, sign in with `minioadmin` for both fields, and create a bucket named `document-intelligence-raw`. The application doesn't create it.

### 5. Start the API and the worker

Use two terminals:

```bash
uv run uvicorn app.api.main:app --reload
```

```bash
uv run celery -A app.worker.celery:celery worker --loglevel=info --pool=solo
```

The first start downloads the search models, which can take a while. The API is ready when this returns `"status":"ok"`:

```bash
curl http://127.0.0.1:8000/health
```

`./cmd.sh start` runs the services and the API together, and `./cmd.sh worker` runs the worker.

### 6. Find a model ID for chat

Chat needs the database ID of an AI model. No endpoint lists them yet, so read them from MongoDB after the API has started once:

```bash
docker compose exec mongodb mongosh document_intelligence \
  -u admin -p admin --authenticationDatabase admin \
  --eval 'db.llm_models.find({}, {name: 1})'
```

Use the value inside `ObjectId('...')` as `model_id`. Then follow the examples in the [README](../README.md#api-usage).

## Local addresses

| Service | Address |
| --- | --- |
| API | <http://127.0.0.1:8000> |
| API documentation | <http://127.0.0.1:8000/docs> |
| MinIO console | <http://localhost:9001> |
| Qdrant dashboard | <http://localhost:6333/dashboard> |
| Flower, the task monitor | <http://localhost:5555> |

Docker already runs Flower. `./cmd.sh flower` uses the same port, so stop the Docker one first if you need it.

## Settings

Settings are read from `.env`. The source is `app/config.py`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | **Required** | MongoDB connection |
| `MONGODB_DATABASE` | `document_intelligence` | Database name |
| `QDRANT_URL` | `http://localhost:6333` | Qdrant address |
| `QDRANT_COLLECTION` | `document_chunks` | Search index name |
| `S3_ENDPOINT` | `http://localhost:9000` | File storage address |
| `S3_ACCESS_KEY` | **Required** | File storage user |
| `S3_SECRET_KEY` | **Required** | File storage password |
| `S3_REGION` | `us-west-1` | File storage region |
| `S3_BUCKET` | `document-intelligence-raw` | Bucket for uploads; must already exist |
| `MAX_UPLOAD_FILES` | `10` | Files per upload |
| `MAX_FILE_SIZE` | `26214400` (25 MiB) | Bytes per file |
| `MAX_TOTAL_UPLOAD_SIZE` | `104857600` (100 MiB) | Bytes per upload |
| `EMBEDDING_MODEL` | `BAAI/bge-m3` | Dense search model; must produce 1,024 values |
| `SPARSE_EMBEDDING_MODEL` | `Qdrant/bm25` | Exact-word search model |
| `HF_TOKEN` | None | Hugging Face token, if the model needs one |
| `OPENAI_API_KEY` | None | Needed for OpenAI chat |
| `GEMINI_API_KEY` | None | Needed for Gemini chat |
| `RERANKER_ENABLED` | `true` | Reorder results for better matches |
| `RERANKER_MODEL` | `BAAI/bge-reranker-v2-m3` | Reranking model |
| `RERANKER_TOP_K` | `10` | Minimum number of results to rerank |

The Redis address isn't a setting. It is fixed to `localhost:6379` in `app/worker/celery.py`.

## Run the tests

```bash
./scripts/download_pdf_fixtures.sh   # once, downloads sample PDFs
./cmd.sh test
./cmd.sh check
```

Tests need a `.env` file and Tesseract, but no running services. The tests in `tests/integration/` use an in-memory search index and run with the rest. The `integration` marker is reserved for tests that need live services. No test uses it yet, so `pytest -m integration` runs nothing.

To see how each sample PDF is classified, run `uv run python -m scripts.inspect_pdf_fixtures`.

## Everyday commands

| Command | What it does |
| --- | --- |
| `./cmd.sh start` | Start the Docker services and the API |
| `./cmd.sh worker` | Start the worker |
| `./cmd.sh stop` | Stop the Docker services and keep their data |
| `./cmd.sh restart` | Restart the Docker services |
| `./cmd.sh flower` | Start the task monitor outside Docker |
| `./cmd.sh test`, `check`, `format` | Run tests, check style or fix style |

Run commands from the project folder, because `.env` is read from there. Data is kept in Docker volumes. `docker compose down -v` deletes all of it.

## Common problems

| Problem | What to do |
| --- | --- |
| MinIO doesn't start | Check that `minio.license` is a file. If it was missing at first start, Docker may have created a folder with that name. Remove the folder, add the file and start again |
| API stops at startup | Check `MONGODB_URI`, that MongoDB is running, and that the models could be downloaded |
| Startup needs too much memory | Set `RERANKER_ENABLED=false`. The embedding models still load |
| Upload fails with `NoSuchBucket` | Create the bucket, then check its name and the storage keys |
| Document stays `QUEUED` | Start the worker and check that Redis is running. If the upload itself returned an error, delete the document and upload it again |
| Document is `FAILED` | Read `error` in `GET /files/{document_id}` and the worker output. Processing is retried up to three times |
| Document stays `PROCESSING` | The worker probably stopped during the work, and the task isn't restarted. Delete the document and upload it again |
| A PDF fails with "closed or encrypted" | It has a password. Remove the password and upload it again |
| Images or scans fail | Run `tesseract --version` in the worker's terminal |
| Chat reports a missing key | Add the key for that model to `.env` and restart the API |
| No search results | Wait for `COMPLETED`, then check that the document has text |
| Many PDF tests fail | Download the sample PDFs and install Tesseract |

## Deployment

**The project isn't ready for a public or shared deployment.** The repository supports running on one computer. It has no login, container image for the application, CI or deployment configuration. The full list is under [Needed before production](decisions-and-gaps.md#needed-before-production).

For a private trial on one server:

1. Follow the setup steps above, but replace every default password in `docker-compose.yml` and `.env`.
2. Keep the service ports closed to the network: 5555, 6333, 6334, 6379, 9000, 9001 and 27017. The Compose file opens all of them, and Docker can bypass some firewalls, so bind them to `127.0.0.1`.
3. Run the API without `--reload`:

    ```bash
    uv run uvicorn app.api.main:app --host 127.0.0.1 --port 8000
    ```

4. Run the API and the worker under a process manager such as systemd, so that they restart.
5. Put a reverse proxy with HTTPS and a login in front of the API.
6. Back up MongoDB and the storage bucket. The search index can be rebuilt only by uploading the documents again.

The API, the worker and Redis must run on the same server, because the Redis address is fixed. With `--pool=solo`, the worker handles one document at a time.

These deployment steps are guidance based on the code. They haven't been tested on a server.
