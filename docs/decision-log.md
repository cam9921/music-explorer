# Music Explorer — Decision Log

> Numbered architectural decisions with rationale and date. When a spec touches an area a decision governs, read the decision **first**, so the reasoning isn't relitigated from memory.

**Entry format:**
```
### DEC-NNN — short decision title

**Date:** YYYY-MM-DD
**Decision:** what was decided, stated as a rule
**Rationale:** why: the trade-offs weighed
**Supersedes:** DEC-MMM if this reverses an earlier decision, else "none"
```

**Conventions:**
- Numbered and append-only, in ascending order. A reversal is a **new** DEC that names the one it supersedes; the old entry stays.
- The decision is stated as a **rule** a spec can enforce, not a narrative.

## Log

### DEC-001 — Review agent does mechanical QA; the human does behavioral testing

**Date:** 2026-12-09
**Decision:** Cursor (the review agent) runs typecheck, lint and tests and checks the diff against the spec's Acceptance Criteria. It does not do "does it feel right" testing; Camden does.
**Rationale:** Inherited from the workflow template (D1). Camden's testing time goes to behavior, not to "does it even compile".
**Supersedes:** none

### DEC-002 — No agent uses the skills mechanism

**Date:** 2026-12-09
**Decision:** Each agent's standing guidance lives in its own config: `CLAUDE.md`, `.cursor/rules/`, the PM checklists. No skills are built. The revisit trigger is recorded in `agent-config/skills.md`.
**Rationale:** Inherited from the template (D2). It's too early to know which area constraints specs keep forgetting.
**Supersedes:** none

### DEC-003 — Camden's statements about his own environment are ground truth

**Date:** 2026-12-09
**Decision:** Project Rule 19. When Camden states something about his machine, tools or runtime observations, the PM acts on it first and reasons second.
**Rationale:** Inherited from the template (D3).
**Supersedes:** none

### DEC-004 — Spotify supplies login, search and playback only

**Date:** 2026-12-09
**Decision:** Relationship data comes from MusicBrainz, Last.fm and Wikidata. No spec uses the Spotify endpoints a new Development Mode app has lost. Every spec that relies on a Spotify endpoint records a check against Spotify's current docs.
**Rationale:** Spotify's Nov 2024 and Feb 2026 changes removed those endpoints for new Development Mode apps. Since Feb 2026 the app owner also needs Premium, and each developer gets one Development Mode client ID.
**Supersedes:** none

### DEC-005 — The server holds every secret and every outside call; the browser is presentation and playback

**Date:** 2026-12-09
**Decision:** Express in `server/` holds all keys and makes every call to Spotify, MusicBrainz, Last.fm, Wikidata and Claude. Graph building and agent tools run there. The browser gets only a short-lived Spotify access token, for the Web Playback SDK. This is the hardest rule — no exceptions.
**Rationale:** Keys in a browser bundle are exposed. One choke point is needed for MusicBrainz's 1 request/second limit and for the cache. The stack (Express backend) was chosen for exactly this.
**Supersedes:** none

### DEC-006 — Disk-backed lookup cache in the server, treated as derived data

**Date:** 2026-12-09
**Decision:** The server caches MusicBrainz, Last.fm and Wikidata responses on disk under `server/.cache/` (gitignored). The cache is always safe to delete. It is never the source of truth and never holds secrets.
**Rationale:** Camden chose a disk cache over in-memory or no cache. MusicBrainz's 1 request/second limit makes repeat graph lookups slow without it, and a disk cache survives server restarts.
**Supersedes:** none

### DEC-007 — Spotify account writes only when a spec explicitly calls for them

**Date:** 2026-12-09
**Decision:** Changes to Camden's Spotify account (playlists, saved library, follows) are allowed, but only in a task whose spec explicitly requires them and names the added scope. Playback control is not a write. No write scope is requested until such a spec exists.
**Rationale:** Camden chose "writes allowed when specced" over read-only. Keeping write scopes out until needed limits the damage a bug or a confused agent tool call can do.
**Supersedes:** none

### DEC-008 — Placeholder CI until the app exists

**Date:** 2026-12-09
**Decision:** CI starts as a placeholder: a living-docs presence check plus the slot gate (no unfilled template slot markers). Task 001 (app scaffold) adds install, typecheck, lint, test and build to the same workflow.
**Rationale:** Camden chose to wire CI now, before any code exists. The placeholder proves the GitHub Actions plumbing works and enforces the slot gate from day one.
**Supersedes:** none

### DEC-009 — Repo layout: npm workspaces `client/`, `server/`, `shared/`

**Date:** 2026-12-09
**Decision:** One repo and one `package.json` at the root with npm workspaces. `client/` is React + Vite, `server/` is Express, and `shared/` holds the server↔client API types both import. Root scripts: `npm run dev` runs both, `npm run build` builds all.
**Rationale:** A shared types package is what makes the API contract typed end to end without code generation. One repo keeps a personal project simple. *PM proposal; Camden may veto before Task 001.*
**Supersedes:** none

### DEC-010 — MBID is the canonical artist key in the graph

**Date:** 2026-12-09
**Decision:** Artist nodes are keyed by MusicBrainz ID. The Spotify ID is a mapped attribute used only for playback. An artist with no MBID match is marked unresolved, not given an invented key.
**Rationale:** MusicBrainz, Last.fm and Wikidata (property P434) all speak MBID, so it is the natural join key for merging sources. *PM proposal; Camden may veto before the first graph task.*
**Supersedes:** none

### DEC-011 — Music Explorer lives in its own private GitHub repo

**Date:** 2026-12-09
**Decision:** The project is pushed to a new private repo, not to the `agentic-devops-training` template repo it was created from. The template repo stays the source of the workflow template.
**Rationale:** Camden's choice. It keeps the template clean for reuse.
**Supersedes:** none
