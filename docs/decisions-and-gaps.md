# Decisions and known gaps

Why the project works the way it does, and what is known to be missing. Gaps are recorded, not scheduled: don't fix one unless it is requested.

- [Decisions](#decisions)
- [Known gaps](#known-gaps)
- [Needed before a frontend](#needed-before-a-frontend)
- [Needed before production](#needed-before-production)
- [Keeping this page useful](#keeping-this-page-useful)

## Decisions

Agreed on 26 December 2026:

| Decision | Reason |
| --- | --- |
| Known gaps in application code stay as they are for now | Rules and documentation come first |
| The frontend will live in `frontend/` in this repository | API and interface changes can be reviewed together |
| React, strict TypeScript, Vite, TanStack Query, Tailwind and shadcn/ui | The API already exists, so a server-side framework adds little |
| Documents are few and short, and each fact has one home | They are easier to keep correct |

Seen in the code. The reasons are inferred, so correct them if they are wrong:

| Choice | Likely reason |
| --- | --- |
| Files are read by a separate worker | OCR and embedding are slow, so uploads can return at once |
| Search combines meaning and exact words | Financial questions often contain exact names, codes and amounts |
| Embedding and reranking models run locally | Only the question and matching text go to an outside AI provider |
| AI model settings are kept in MongoDB | They can be changed without a release |
| Mixed PDFs use OCR only on some pages | It is faster and keeps the original text where it exists |

## Known gaps

Found on 26 December 2026 by reading the code. Items marked ✔ were also confirmed by running the code with stand-ins for the outside services.

### Can give wrong or missing results

- **Some scanned PDFs lose their text.** ✔ If every page is a scan with a few typed characters on it, such as a page number, only those characters are kept. The document still becomes `COMPLETED`. The OCR step in `app/services/parsers/pdf/image.py` skips pages that already have text.
- **Only the first page of a multi-page TIFF or GIF is read.** ✔ The rest is dropped without an error. Code: `app/services/parsers/image.py`.
- **Retries can create duplicates.** ✔ If processing fails after chunks are saved, the next attempt saves them again. Code: `app/worker/tasks/ingestion.py`.
- **Spreadsheets, CSVs and images often become one chunk.** ✔ Text is split only at blank lines. A test CSV with 5,000 rows became one chunk of about 123,000 characters, too much to match precisely. Code: `app/services/chunking.py`.
- **Sources have no location.** Chunk metadata is always empty, so an answer can't point to a page, sheet or slide.
- **Some Office content is skipped.** ✔ Word headers and footers, PowerPoint notes and grouped shapes, and Excel number formats. An Excel formula is empty if the file has no saved result for it.
- **CSV and text files must be UTF-8.** ✔ In other encodings, characters such as `é` and `£` are replaced.
- **An old error can remain.** ✔ A document that succeeds on a retry is `COMPLETED` but keeps the earlier `error`.
- **A document can stay `PROCESSING` forever.** If the worker is stopped or crashes, the task isn't picked up again.
- **An upload can stay `QUEUED` forever.** ✔ This happens if file storage or Redis fails after the record is created.
- **Deleting a document while it is being processed** can leave chunks behind in the search index.
- **The same file can be uploaded twice** and then appears twice in results.
- **Empty text files are `COMPLETED`** even though nothing in them can be found.

### Errors

- **System faults can look like user mistakes.** ✔ A missing AI key returns 400.
- **Provider failures cut off a streamed answer** without an error message. ✔ In normal chat they return a plain 500.
- **Unexpected errors have no request ID and no browser access headers.** ✔ A frontend would see them as a network failure.
- **Permanent failures are retried too,** such as a damaged or locked file.
- **The app writes no logs of its own.** Only server and Celery output exists.
- **Search, chat and delete return 500 until the first document is indexed,** because the Qdrant collection doesn't exist yet. ✔

### Speed and size

- **Listing documents loads their full text,** then leaves it out of the reply.
- **Each image goes through full-page OCR twice.** Code: `app/services/parsers/image.py`.
- **Task results include the full document text,** which is also stored in Redis.
- **Text and metadata share one MongoDB record,** which can't be larger than 16 MB.

### Security

- **Document text can carry instructions to the AI.** The prompt limits answers to the supplied text, but nothing separates trusted from untrusted text.
- Login is covered under [Needed before production](#needed-before-production).

### Test coverage

- The search and chat endpoints, deletion, reranking, file storage, and the Word, PowerPoint and image parsers have no tests of their own.
- No test runs against live services.

### Leftovers

- `app/services/parsers/image.py` has an extra OCR step for lines containing "paneer" or "torta".
- `recreate_collection` and `health_check` in `app/services/vectors.py`, `get_by_document` in `app/services/chunks.py`, and most of `app/services/llm/model_service.py` are unused.
- The document ID check is repeated five times in the routes, with two different messages.
- Three test files are empty: `test_llm_factory.py`, `test_llm_model.py` and `test_llm_model_service.py` in `tests/services/`.
- The parser and provider factories use three different styles. New code copies `app/services/llm/factory.py`.

## Needed before a frontend

- An endpoint that lists AI models, because chat requires a model ID.
- Sources in streamed answers.
- Declared response models on the file and search endpoints, so TypeScript types can be generated.
- The frontend's address in the allowed origins in `app/api/main.py`. Only port 3000 is allowed, and Vite uses 5173 by default.
- Login, if anyone other than the owner will use it.

## Needed before production

- **Login and permissions.** Anyone who can reach the API can read and delete every document.
- **Container images** for the API and worker. There is no Dockerfile.
- **Automated checks and releases.** There is no CI or deployment configuration.
- **A configurable Redis address.** It is fixed to `localhost` in `app/worker/celery.py`.
- **Configurable allowed origins.** They are fixed in `app/api/main.py`.
- **Private services.** `docker-compose.yml` uses default passwords, open ports and some `latest` images.
- **Backups and monitoring.** Neither exists.

See [Deployment](setup.md#deployment) for what can be run today.

## Keeping this page useful

- Add a decision when someone would otherwise ask "why is it like this?"
- When a gap is fixed, delete it here in the same pull request.
