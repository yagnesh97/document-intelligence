# Document Intelligence

Backend API that answers questions about uploaded financial documents. FastAPI takes requests, a Celery worker reads and indexes files, and OpenAI or Gemini writes answers. There is no frontend yet; it will live in `frontend/`.

## Commands

- Install: `uv sync --all-groups`
- Local services: `docker compose up -d`
- API: `uv run uvicorn app.api.main:app --reload`
- Worker: `./cmd.sh worker`
- One test file: `uv run pytest tests/services/test_chunking.py`
- All tests: `./cmd.sh test`
- Lint and format check: `./cmd.sh check`
- Fix lint and format: `./cmd.sh format`

Before calling a change done, run its tests and `./cmd.sh check`.

## Read before you change

| Task | Document |
| --- | --- |
| Upload, search or chat flow; where data is stored | `docs/architecture.md` |
| What a feature does, its files and limits | `docs/features.md` |
| Add a file type, AI model, provider, endpoint or setting | `docs/how-to-change.md` |
| Something looks odd or wrong | `docs/decisions-and-gaps.md` |
| Install, configure, run or deploy | `docs/setup.md` |

Coding rules are in `.claude/rules/` and load when you open a matching file. Read the matching rule file yourself before creating the first file in a new area.

The documents say where to look and why. Always open the files you are about to change; if a document and the code disagree, trust the code and correct the document.

## Working agreements

- Keep changes small and limited to the request.
- Known gaps in `docs/decisions-and-gaps.md` are left on purpose for now. Don't fix them unless asked, and don't copy them into new code.
- Update the affected document in the same pull request as the code. Each fact has one home; link to it instead of repeating it.
- In documents, name files but don't copy code or line numbers.
- Never commit `.env`, `minio.license`, keys or real financial documents.

## Traps

- Settings load on import, so tests need `MONGODB_URI`, `S3_ACCESS_KEY` and `S3_SECRET_KEY` set. Copying `.env.example` to `.env` is enough.
- On a fresh copy, PDF tests fail until you run `scripts/download_pdf_fixtures.sh` and install Tesseract.
- Restart the worker after changing code it uses. It does not reload.
- Editing an existing entry in `app/data/llm_models.json` does not change its provider or model in a database that already has it.
- Changing how text is split or embedded affects new uploads only. There is no command to rebuild the index.
