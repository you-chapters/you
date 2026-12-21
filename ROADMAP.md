# Roadmap

## Initial version — diary basics

1. Support entry creation and reading, treating saved entries as permanent like a paper diary.
2. Simplify the UI to an entry list and calendar; selecting a date shows its entries.
3. Keep the existing embedding and attribute-generation behavior for now, including tags such as people, places, mood, and topics.

The first version is about reliable journaling and date-based browsing. Embeddings and extracted attributes remain as they are for now; revisit which attributes to generate and how to use them later. They are not a requirement to ship search or analysis now.

Editing and deletion are optional future possibilities, not part of the initial version. Revisit them only if the product direction changes.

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
