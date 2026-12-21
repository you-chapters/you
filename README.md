# YOU

YOU is a private diary: write entries, revisit them by date, and keep the data needed for future features.

## Starting scope

- Create, view, edit, and delete diary entries.
- Browse entries in a simple list and a calendar; selecting a date shows its entries.
- Generate and store an embedding for each entry.
- Extract basic people and place tags asynchronously, where practical.
- Keep the UI focused on writing and reading entries, not analysis dashboards.

Embeddings and extracted tags are stored for later experimentation. The initial app does not need to use them for search, Q&A, narratives, or insights.

## Out of scope for the initial version

- Narrative and phase generation, including scheduled jobs.
- Q&A, semantic-search experiences, summaries, and personality or insight features.
- Scheduled email or other recurring analysis.

Ideas for these features remain in [ROADMAP.md](ROADMAP.md) and [GROWTH_FEATURES.md](GROWTH_FEATURES.md) as a parking lot, not a commitment to build them next.

## Architecture

This repository contains product direction and planning. The application code is maintained in sibling repositories:

- `../you-api` — FastAPI, AWS Lambda, and DynamoDB
- `../you-ui` — React SPA

The API and UI are separate services, authenticated with Cognito. The API owns entry persistence and the asynchronous embedding/tagging pipeline; the UI presents the entry list and calendar.
