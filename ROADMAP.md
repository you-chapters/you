# Roadmap

## Small gaps in existing features

**Narrative Stage 2** — `handler_narrative.py` Lambda and EventBridge rules (Sunday 23:55 UTC weekly, 1st of month 00:05 UTC) are documented in `you-api/docs/narrative-recap.md` but not implemented. Right now narratives are lazy (generated on first request). Stage 2 would pre-generate them for all active users so the dashboard loads instantly.

**`embedding_port.py` dead code** — `app/embedding/embedding_port.py` in you-api is an unused leftover from a refactor.

~~**Mood chip missing from PhaseCard**~~ — Fixed. `mean_mood` is now rendered as a coloured chip (green/gray/red) in the `PhaseCard` chip row, alongside topics, people, and locations.

---

## Phase 4 — Personality Layer

- **Cross-phase signal trends** — how dominant topics, mood, and people change from phase to phase
- **Recurring pattern detection** — things that appear in every phase regardless of context
- **Phase comparison** — side-by-side view of two phases: mood delta, topic overlap, people in common
- **Personality summary** — LLM-generated prose portrait derived from all phase signals, periodically refreshed

Likely: `PersonalityService`, `/personality` endpoint, dedicated UI page.

---

## Phase 5 — Insight Engine

- **Transition detection** — identify when and why phase shifts happened
- **Non-obvious pattern surfacing** — things you wouldn't notice yourself (e.g. mood consistently drops before travel)
- **Predictive/reflective insights** — "you're in a phase that looks like phase 2 from 2023; here's what happened next"

Most LLM-intensive phase. Needs a large entry corpus to be useful.

---

## Quality-of-life features

| Feature | Effort | Notes |
|---|---|---|
| **Mood chart** | Low | Data already extracted — needs a time-series visualization on the dashboard |
| **Entity pages** | Low–medium | Click a person/location chip → dedicated page with all mentions and a timeline |
| **Entry deletion** | Low | Remove a single entry from DynamoDB + Pinecone; no pipeline re-trigger needed |
| **Export** | Low | `GET /entries/export` returning JSON or markdown; no new infra |
| **Streak counter** | Low | Consecutive days with entries |
| **Admin toggle (activate/deactivate)** | Low | See below |

### Admin toggle

A private `/admin` page (no NavBar link — direct URL only) with a single activate/deactivate button. Replaces the current approach of manually editing 6 UI files + 3 CDK lines + deploying both stacks.

**API:**
- `GET /admin/status` → `{ active: bool }` — reads `/you-api/active` from SSM
- `POST /admin/toggle` → flips SSM value + calls boto3 `enable_rule`/`disable_rule` on the 3 EventBridge rules (weekly phase, weekly narrative, monthly narrative), returns new status

**UI:**
- `AppStatusContext` — fetches `GET /admin/status` on app mount, provides `active: bool` to the component tree
- All 6 existing hardcoded-`disabled` points (NavBar New Entry link, NewEntryPage save, AskPage ask, NarrativeCard refresh, PhasesPage refresh, EntriesViewPage search) read from context instead
- `/admin` page — shows "App is active / inactive" + one toggle button; protected by Cognito like all other routes

---

## Priority order

1. Narrative Stage 2 — finishes existing work
2. Mood chart + entity pages — high value, low effort, data already exists
3. Entry deletion — lets users remove accidental entries; no pipeline complexity
4. Phase 4 — when there's enough phase history for cross-phase comparisons to be meaningful
5. Phase 5 — needs a large corpus; long-term

---

## Brainstorm — Active Partnership (undecided, under consideration)

The current roadmap is mostly the system analyzing the user. These ideas flip that: the app becomes a thinking partner that changes the daily writing habit.

### Guided Entry *(recommended starting point)*

Instead of a blank textarea, the entry form opens with 2–3 questions generated from the last 7–14 entries — not generic ("what are you grateful for?") but specific to what's unresolved, absent, or shifted in mood. The user can ignore them and write freely.

- Lowers the activation barrier for starting an entry
- Self-reinforcing: the more you write, the better the prompts
- Tech: `GET /entries/prompts` → embed recent entries + gpt-4o-mini → 2–3 reflection questions
- Inspired by Pausa

### Open Threads / Unfinished Stories

The diary is full of unresolved narratives — a job application, a difficult conversation, a health thing. The app tracks topics that were opened but never closed. After some silence it surfaces: *"3 months ago you were wrestling with X. You never wrote about what happened."*

- Psychologically grounded in the Zeigarnik effect — we carry unfinished things
- A prompt to close the loop often unlocks a meaningful entry that wouldn't otherwise happen
- Tech: LLM detects open-ended topics on write; weekly job surfaces stale threads; shown as a card on the dashboard or entry form

### Values Drift

Over time, entries reveal what you *actually* spend mental energy on versus what you might want to prioritize. The app surfaces the gap periodically: *"You mention family as important, but the last 60 days are 80% work-focused. Your mood peaks in exercise entries, which appear twice a month."*

- Not judgmental — just honest
- Presented as a periodic "life audit" card, not a dashboard stat
- Only becomes meaningful with months of ground truth
