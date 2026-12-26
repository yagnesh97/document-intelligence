# How to change the project

Short recipes for common changes. Each lists the files to touch, in order. Finish every change with the [final checks](#final-checks).

- [Add a file type](#add-a-file-type)
- [Add a model from OpenAI or Gemini](#add-a-model-from-openai-or-gemini)
- [Add an AI provider](#add-an-ai-provider)
- [Add an endpoint](#add-an-endpoint)
- [Add a setting](#add-a-setting)
- [Change the answer prompt](#change-the-answer-prompt)
- [Change how text is split or embedded](#change-how-text-is-split-or-embedded)
- [Start the frontend](#start-the-frontend)
- [Final checks](#final-checks)

## Add a file type

1. Create one parser in `app/services/parsers/` that extends `BaseParser` and returns a `ParsedDocument`. `word.py` is a good model.
2. Put a blank line between parts that should be found separately, because text is split there.
3. Raise `ValueError` when no text can be read.
4. Register its extensions in `app/services/parsers/__init__.py`. Upload checks use the same list, so routes don't change.
5. Test the parser with a small real file, and add the extension to `tests/services/parsers/test_factory.py`.
6. Update the table in `docs/features.md` and the file types in `README.md`.

## Add a model from OpenAI or Gemini

1. Add the model name to `OpenAIModel` or `GeminiModel` in `app/models/llm_model.py`.
2. Add an entry with a new, unique `name` to `app/data/llm_models.json`.
3. Restart the API. The entry is added to MongoDB at startup.

Don't reuse an existing `name`. For a record that already exists, startup updates only its description fields, not its provider, model or limits. Change those in MongoDB.

## Add an AI provider

1. Add its LangChain package with `uv add`.
2. Add the provider to `app/models/llm_provider.py`.
3. In `app/models/llm_model.py`, add its key name to `CredentialRef`, a model list, and that list to the `model` field.
4. Add the key to `app/config.py` and `.env.example`.
5. Create `app/services/llm/providers/<name>.py`, following `openai.py`.
6. Add it to `providers/__init__.py` and to the lookup table in `app/services/llm/factory.py`.
7. Add an entry to `app/data/llm_models.json`.
8. Cover a missing key, a wrong key name and a successful setup in `tests/services/llm/`.
9. Update `docs/setup.md` and `docs/features.md`.

## Add an endpoint

1. Define the request and response models in `app/models/`.
2. Put the work in a service.
3. Add a short route in `app/api/routes/`, one file per resource, with a declared response model.
4. If it is a new route file, include its router in `app/api/main.py`.
5. Test success, bad input and not found in `tests/api/`.
6. Update `docs/features.md` and the endpoint table in `README.md`.

## Add a setting

1. Add it to `Settings` in `app/config.py`, with a safe default where possible.
2. Add it to `.env.example`.
3. Add it to the table in `docs/setup.md`.

## Change the answer prompt

1. Edit `app/prompts/prompts.json`.
2. Restart the API, because the prompt is kept in memory.
3. Try questions the documents can answer and some they can't. Automated tests don't judge answer quality.

## Change how text is split or embedded

- **Splitting:** `app/services/chunking.py`
- **Embedding model:** `EMBEDDING_MODEL`. The vector size, 1024, is fixed in `app/services/vectors.py` and must match the model.

Existing documents keep their old chunks. There is no rebuild command, so upload them again. If the vector size changes, the Qdrant collection must also be recreated, which deletes everything in the index.

## Start the frontend

1. Read `.claude/rules/frontend.md` for the stack, folders and design rules.
2. Settle the items under [Needed before a frontend](decisions-and-gaps.md#needed-before-a-frontend).
3. Create the app in `frontend/`, and add its commands to `CLAUDE.md` and `docs/setup.md`.
4. Write `docs/design.md` once the first screens exist.

## Final checks

1. Run the tests for what you changed, then `./cmd.sh test`.
2. Run `./cmd.sh check`.
3. Update the affected documents in the same pull request.
