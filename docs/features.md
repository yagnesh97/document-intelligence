# Features

What each feature does, where its code is and what it can't do yet. Request examples are in the [README](../README.md#api-usage), and the running API lists every endpoint at `/docs`.

- [Upload documents](#upload-documents)
- [Read file contents](#read-file-contents)
- [Track documents](#track-documents)
- [Delete a document](#delete-a-document)
- [Search](#search)
- [Ask a question](#ask-a-question)
- [Stream an answer](#stream-an-answer)
- [AI models](#ai-models)
- [Health check](#health-check)
- [Shared API behaviour](#shared-api-behaviour)

## Upload documents

Accepts one or more files, stores them and queues each for reading.

- **Endpoint:** `POST /files`
- **Code:** `app/api/routes/files.py`, `app/services/ingestion.py`
- **Default limits:** 10 files, 25 MiB each and 100 MiB together. All can be changed in [settings](setup.md#settings).
- **Good to know:** all files are checked first. If one is refused, none is stored. The type is judged by file extension, not by content.

## Read file contents

The worker turns each file into text.

| File types | How the text is read | Text layout |
| --- | --- | --- |
| `.txt` | As UTF-8 | Unchanged |
| `.csv` | As UTF-8 | Unchanged; metadata lists columns and row count |
| `.xls`, `.xlsx` | Cell values, not formulas | One `[Sheet: name]` block per sheet |
| `.docx` | Paragraphs, then tables | Tables come after all paragraphs |
| `.pptx` | Text boxes and tables | One `[Slide n]` block per slide |
| `.pdf` | Direct text, OCR or both, chosen by page | One block per page |
| `.png`, `.jpg`, `.jpeg`, `.tif`, `.tiff`, `.bmp`, `.webp`, `.gif` | OCR | Rows from top to bottom |

- **Code:** `app/services/parsers/`, `app/worker/tasks/ingestion.py`
- **Limits for all types:** tables become plain text, and OCR reads English only. A spreadsheet or CSV often becomes [one large chunk](decisions-and-gaps.md#known-gaps).
- **Not read:**
    - Older `.doc` and `.ppt` files, and PDFs with a password. The first two are refused at upload; the PDF fails during reading.
    - Pages after the first in a `.tiff` or `.gif`.
    - Headers and footers in Word.
    - Speaker notes and grouped shapes in PowerPoint.
    - Number formats in Excel. `$1,234.50` is read as `1234.5`, and 12.5% as `0.125`. Hidden sheets are read.
- **Watch out:** a fully scanned PDF that also has a few typed characters on every page, such as page numbers, [loses its scanned text](decisions-and-gaps.md#known-gaps).

## Track documents

Lists documents, newest first, or shows one with its status, text and metadata.

- **Endpoints:** `GET /files`, `GET /files/{document_id}`
- **Code:** `app/api/routes/files.py`, `app/services/documents.py`
- **Good to know:** after an upload, check the document until it is `COMPLETED` or `FAILED`. [What each status means](architecture.md#document-status).
- **Limits:** the list can be filtered by status only. There is no notification when a file is ready.

## Delete a document

Removes the document from the search index, database and file storage. This can't be undone.

- **Endpoint:** `DELETE /files/{document_id}`
- **Code:** `app/services/documents_delete.py`
- **Limits:** if a step fails, the earlier steps are not reversed. Sending the delete again continues the clean-up.

## Search

Finds the chunks that best match a question, by meaning and by exact words.

- **Endpoint:** `GET /search`
- **Code:** `app/services/search.py`, `vectors.py`, `embeddings.py`, `reranker.py`
- **Options:** 1 to 20 results, 5 by default; one document or all of them.
- **Limits:** results have no page, sheet or slide number, because chunk metadata is always empty.

## Ask a question

Finds relevant chunks, sends them to an AI model and returns the answer with its sources. The prompt tells the model to use only the supplied text.

- **Endpoint:** `POST /chat`
- **Code:** `app/services/llm/rag_service.py`, `app/prompts/prompts.json`
- **Good to know:** if no text is found, a fixed reply is returned and no AI model is called.
- **Limits:** each question stands alone; earlier messages are not remembered. The matching text leaves your system and goes to OpenAI or Google.

## Stream an answer

Sends the answer in pieces as it is written.

- **Endpoint:** `POST /chat/stream`
- **Code:** `app/api/routes/chat.py`, `app/services/llm/rag_service.py`
- **Good to know:** each message is `{"token": "..."}`, or `{"error": "..."}` for a known problem such as a missing key. `[DONE]` ends a successful answer.
- **Limits:** sources are not sent. If the AI provider itself fails, the stream stops without an error message.

## AI models

Two models are ready to use once their key is set: `gemini-primary` and `openai-primary`.

- **Code:** `app/data/llm_models.json`, `app/services/llm/model_service.py`, `app/services/llm/factory.py`
- **Good to know:** settings are copied to MongoDB when the API starts. Chat needs the model's database ID, not its name. [How to find it](setup.md#6-find-a-model-id-for-chat).
- **Limits:** no endpoint lists or edits models. A model with `enabled` set to false is refused. `reasoning_effort` works for Gemini only; for OpenAI it is ignored.

## Health check

Confirms that the API is running and can reach MongoDB.

- **Endpoint:** `GET /health`
- **Code:** `app/api/main.py`
- **Limits:** it doesn't check Redis, Qdrant, S3 or the worker.

## Shared API behaviour

- **IDs** are 24-character MongoDB IDs, sent as text.
- **Errors** look like `{"detail": "..."}`.

    | Code | Meaning |
    | --- | --- |
    | 400 | Refused value, such as an invalid ID, file type or size |
    | 404 | Document not found |
    | 422 | A field is missing or has the wrong type; `detail` is a list |
    | 500 | System fault; the body is plain text, not JSON |

- **Streaming always starts with 200,** so check each message for `error`. An invalid document ID is the exception and returns 400.
- **Every reply except a 500** has `X-Request-ID` and `X-Process-Time` headers. Send your own `X-Request-ID` to have it returned. It isn't logged.
- **Code:** `app/api/middleware.py`, `app/api/main.py`
