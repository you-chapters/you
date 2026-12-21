# YOU — meta-repo

This repository holds product direction and planning for YOU. Application code lives in sibling repositories:

- `../you-api` — FastAPI + AWS Lambda + DynamoDB
- `../you-ui` — React SPA

## Current product direction

Start with a small, dependable diary:

- Entries support creation and reading.
- The UI focuses on an entry list and a calendar. Selecting a date shows that day's entries.
- Treat saved entries as permanent, like a paper diary. Editing and deletion are optional future possibilities, not initial requirements; only implement them if this direction is explicitly revisited.
- Keep the existing embedding and attribute-generation behavior for now, including extracted tags such as people, places, mood, and topics. Revisit the generated attributes later.
- Embeddings and attributes are stored for future use; the initial UI does not need semantic search, Q&A, or analytics built on them.

Do not build or run narrative or phase generation in the initial version. This includes scheduled jobs and generation endpoints. Keep those ideas in the roadmap as deferred possibilities rather than current requirements.

## Cross-project boundaries

The API owns authentication, entry persistence, and asynchronous embedding/tag extraction. The UI is a static React SPA and consumes the API. Cognito remains the authentication boundary; user identity must come from the verified token, not request-body input.

The exact API contract and calendar interaction should be documented in the implementation repositories before those changes are made. Resolve whether entries are immutable before implementing update/delete behavior; if mutability is chosen, keep embeddings and extracted attributes synchronized with entry changes. Keep attribute fields and lifecycle consistent across API and UI.

## Product principles

- Diary entries are private user data; preserve user-level access controls throughout retrieval and mutation.
- Treat entries as permanent by default. Do not implement editing or deletion in the initial version; they remain optional ideas to revisit later.
- Keep the existing embedding and attribute-generation behavior for now; revisit its scope and fields separately.
- Keep the first release focused on writing, reading, and date-based browsing. Treat search, Q&A, narratives, phases, and other analysis as deferred.

## Planning documents

- `README.md` — current product scope
- `ROADMAP.md` — current baseline and deferred feature ideas
- `GROWTH_FEATURES.md` — parked product ideas
- `archive/` — historical implementation material
