---
paths:
  - "app/**"
  - "tests/**"
---

# Backend rules

## Simple

- One function, one job. Aim for under 50 lines.
- Build only what is used now. No methods, options or parameters "for later".
- Use early returns, clear names and plain statements over clever one-liners.
- Comments explain why, not what.
- Remove experiments and unused code from your own change before finishing.
- Add type hints to every function, including its return type.

## Classes and functions

- Use a class when it holds something (a client, a loaded model) or has real variants (`BaseParser`, `BaseLLMProvider`).
- Otherwise use a plain function. Don't create a class with no state.
- Add a base class or factory only when two real variants exist. Copy the lookup table in `app/services/llm/factory.py`.
- Keep inheritance one level deep.
- Existing classes without state stay as they are unless a task is about them.

## Don't repeat yourself

- The same business rule in two places: share it now.
- Code that only looks similar: wait for the third copy.
- Every setting lives in `app/config.py`, with an entry in `.env.example`.
- No `utils.py` or `helpers.py`. Name a file after what it does.

## Layers

- Routes check input, call a service and return a declared response model. No database or model calls.
- Services do the work and never import FastAPI or raise `HTTPException`.
- The worker runs the steps in order and holds little logic.
- Data passed between layers is a Pydantic model or dataclass, not a plain dictionary.

## Failures

- Every background step must be safe to run twice, because Celery retries it.
- Keep user mistakes (4xx) separate from system faults (5xx). A missing server key is a system fault.
- Catch specific exceptions. Never hide one.
- Log failures with the document ID. Never log document text, questions or keys.

## Speed

- Fetch only the fields you need, and process in batches.
- Don't repeat slow work such as OCR, embedding or model loading.
- Measure before adding a cache or async code. Otherwise choose the readable version.

## Tests

- Put a test at the same path under `tests/` as the file it checks.
- Test what the change does and how it fails.
- Use small real files for parsers. Mock only outside services.
- Mark tests that need live services with `@pytest.mark.integration`.
