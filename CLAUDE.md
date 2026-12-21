# YOU — meta-repo

This repository holds product direction and planning for YOU. Application code lives in sibling repositories:

- `../you-api` — FastAPI + AWS Lambda + DynamoDB
- `../you-ui` — React SPA

## Current product direction

Start with a small, dependable diary:

- Entries support create, read, update, and delete.
- The UI focuses on an entry list and a calendar. Selecting a date shows that day's entries.
- Entries receive generated embeddings. Basic people and place extraction is desirable, but should stay lightweight and asynchronous.
- Embeddings and tags are stored for future use; the initial UI does not need semantic search, Q&A, or analytics built on them.

Do not build or run narrative or phase generation in the initial version. This includes scheduled jobs and generation endpoints. Keep those ideas in the roadmap as deferred possibilities rather than current requirements.

## Cross-project boundaries

The API owns authentication, entry persistence, and asynchronous embedding/tag extraction. The UI is a static React SPA and consumes the API. Cognito remains the authentication boundary; user identity must come from the verified token, not request-body input.

The exact API contract, calendar interaction, embedding lifecycle on entry updates/deletes, and tag fields should be documented in the implementation repositories before those changes are made. Keep those decisions consistent across API and UI.

## Product principles

- Diary entries are private user data; preserve user-level access controls throughout retrieval and mutation.
- Entry editing is part of the requested CRUD scope. When an entry changes or is deleted, keep its embedding and extracted metadata in sync so stale content cannot be returned by future features.
- Keep the first release focused on writing, reading, and date-based browsing. Treat search, Q&A, narratives, phases, and other analysis as deferred.

## Planning documents

- `README.md` — current product scope
- `ROADMAP.md` — current baseline and deferred feature ideas
- `GROWTH_FEATURES.md` — parked product ideas
- `archive/` — historical implementation material
