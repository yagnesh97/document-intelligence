---
paths:
  - "frontend/**"
---

# Frontend rules

Stack: React, strict TypeScript, Vite, TanStack Query, Tailwind and shadcn/ui.

## Folders

```text
frontend/src/
├── main.tsx       starts the app
├── App.tsx        layout and routes
├── api/           client.ts, generated schema.d.ts, one file per resource
├── features/      documents/, chat/, search/
├── shared/        ui/ and helpers used by two or more features
└── styles/        theme.css: colours, spacing, type sizes
```

- Add a folder only when its first file exists.
- Code used by one feature stays in that feature. Move it to `shared/` when a second one needs it.
- One feature never imports from another.
- Names: `PascalCase.tsx` for components, `useName.ts` for hooks. Tests sit beside the file.

## React

- Small function components with one job. Move logic into a hook when it hides the layout.
- Calculate a value from props or state instead of storing a second copy.
- Use effects only to connect to something outside React. Not for loading data or copying state.
- Server data belongs to TanStack Query. React state is for the interface only.
- No global store and no manual memoization until a measured problem needs it.

## TypeScript

- Strict mode. No `any`; use `unknown` and check it.
- Generate API types from the backend's `/openapi.json`. Never edit `schema.d.ts` by hand.
- Model states so that impossible ones can't exist, for example with a union on `status`.
- Only `api/client.ts` calls `fetch`.

- Handle every API error in `api/client.ts`: JSON details, plain-text 500s and `error` messages inside a stream.

## Safety and tests

- Show answers and document text as text or sanitized Markdown, never as raw HTML.
- Never put a secret in frontend code; everything there is public.
- Test what the user sees and does, with Vitest and Testing Library. Cover the error and empty states.

## Design

- Two main screens: Documents (upload, status, delete) and Chat (question, answer, sources).
- Show sources beside every answer.
- Every view handles loading, empty, error and ready. An error says what to do next.
- Show status in plain words as well as colour: "Reading your file", not `PROCESSING`.
- Right-align numbers and use equal-width digits.
- Take colours, spacing and type sizes from the theme. Support light and dark.
- Works on a phone and with a keyboard, with labels on every input and readable contrast.

Check "Needed before a frontend" in `docs/decisions-and-gaps.md` before building against the API.
