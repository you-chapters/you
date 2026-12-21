# Roadmap

## Initial version — diary basics

1. Support entry creation, reading, editing, and deletion.
2. Simplify the UI to an entry list and calendar; selecting a date shows its entries.
3. Generate and store embeddings for entries. Keep embeddings synchronized when entries are edited or deleted.
4. Add lightweight asynchronous extraction for people and places if it does not complicate the core write path.

The first version is about reliable journaling and date-based browsing. Embeddings and extracted data are groundwork for later experiments, not a requirement to ship search or analysis now.

### Explicitly deferred

- Narrative and phase generation, including scheduled generation and related UI.
- Semantic search, grounded Q&A, summaries, and insight/personality features.
- Scheduled digests, email, and other recurring analysis.

Do not treat any existing scheduled narrative or phase jobs as part of the target design. Their removal can be implemented alongside the application reset.

## Future idea parking lot

These are possibilities to revisit after the diary basics are in place; none is a commitment or priority order.

- **Guided entry prompts** — optional reflection questions informed by recent writing.
- **Open threads** — identify topics that seem unresolved and let the user revisit them.
- **Values and pattern reflection** — help users notice changes in what occupies their attention.
- **Voice entry and transcription** — reduce friction for writing.
- **Import and export** — bring in existing journals and make user data portable.
- **Mood and entity views** — explore extracted moods, people, and places over time.
- **Semantic search and grounded Q&A** — retrieve relevant entries and answer from diary content.
- **Narrative recaps and phases** — generate optional summaries or timelines from entries.
- **Weekly digest, streaks, and other return prompts** — revisit only if they support the product.

Keep the archived phase design in `archive/` as historical material, not as an active specification.
