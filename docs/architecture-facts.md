# Music Explorer — Key Architecture Facts

> Layer B2, filled for this project. These are the **hard technical constraints every spec must enforce.** Specs cite the facts that apply; `CLAUDE.md` carries the most easily-broken ones for the coding agent; the review agent flags the ones visible in a diff. Each fact names the decision (`docs/decision-log.md`) that established it. To change a fact, add a new DEC that supersedes the old one, then edit the fact here in the same commit.

**Repo layout these facts refer to (DEC-009):** an npm-workspaces repo with three packages:
- `client/` — React + Vite + Cytoscape.js. Runs in the browser.
- `server/` — Node.js + Express. Holds the keys and calls every outside service.
- `shared/` — TypeScript types for the server↔client API, imported by both.

---

## Process / layer boundaries

### Secrets and outside services live in the server — **this is the hardest rule, no exceptions**
The browser (`client/`) never holds the Spotify client secret, the Spotify refresh token, the Anthropic API key or the Last.fm API key, and never calls MusicBrainz, Last.fm, Wikidata or the Claude API directly. It talks only to our own server, over `/api/*`. The **single sanctioned exception** is the Spotify Web Playback SDK. It runs in the browser and needs a short-lived Spotify *access* token, which the server hands out through one endpoint. Spotify's own search and playback-control calls also go through the server. *Why: anything in a browser bundle can be read by whatever loads the page. Having one choke point gives one place for keys, rate limits, caching and logging. DEC-005.*

### The browser does presentation and playback; the server does the thinking
`client/` renders the graph, the chat panel and the player, and sends user input to the server. These happen in `server/`, never in `client/`: building the graph (turning source data into nodes and edges), merging data from several sources, and running in-app agent tools. *DEC-005.*

### The in-app agent acts only through its tool suite
The in-app Claude never gets raw HTTP access, file access or the ability to run code. Every action it can take is a tool listed in `docs/agent_tools.md` and carried out by server code. Tools are grouped by capability, one per kind of user intent (Rule 17). A tool result reports **what actually happened**, not what was requested. For example, "play" checks the playback state before it reports success. *Why: a catch-all tool, or one that reports success without checking, makes the agent claim things that did not happen. DEC-005, Rule 17.*

## Data sources

### Spotify is for login, search and playback only
Relationship data comes from MusicBrainz, Last.fm and Wikidata: related artists, genres, eras and styles, discography and influences. It **never** comes from the Spotify endpoints a new Development Mode app has lost: Related Artists, Recommendations, Audio Features/Analysis, Artist Top Tracks, album metadata, New Releases. Before a spec relies on **any** Spotify endpoint or response field, the PM checks Spotify's current Web API reference and records the check (date and link) in the spec. *Why: Spotify cut Development Mode access in Nov 2024 and Feb 2026, and an endpoint that appears in old tutorials may return 403. DEC-004.*

### The MusicBrainz ID (MBID) is the canonical artist identity
In the graph, an artist node is keyed by its MBID. Last.fm accepts MBIDs, and Wikidata links to them (property P434). The Spotify artist ID is a *mapped attribute* on the node, used only to play music. It is never the key that merges sources. If an artist has no MBID match, the node is marked unresolved; it is not given a made-up key. *Why: three sources with three ID schemes need one join key, and MBID is the one the open sources share. DEC-010.*

### The graph is data; Cytoscape is a rendering detail
The server returns graph data as the typed `shared/` structure: nodes, edges, each edge's relationship type and source. Only the client's graph-view module knows Cytoscape exists. The server never sends Cytoscape-specific structures or HTML. *Why: the data model outlives the rendering library. DEC-005.*

## Outside-service etiquette

### MusicBrainz: at most 1 request per second, with an identifying User-Agent
Every MusicBrainz call goes through **one** server-side client. That client queues requests to at most one per second and sends `User-Agent: MusicExplorer/<app version> ( <contact from MB_CONTACT env var> )`. A 503 response means "slow down": back off and retry. Never parallelize MusicBrainz calls, and never bypass the shared client. *Why: MusicBrainz rate-limits by IP and blocks clients that misbehave or that have generic User-Agents.*

### Every outside source has exactly one client module
Last.fm, Wikidata, Spotify and Claude each get one server module that owns auth, headers, rate-limit handling and error mapping. Feature code calls those modules, never `fetch` against an outside host. *Why: one place to fix when a service changes its rules, which they all do.*

## Persistence

### The lookup cache is derived, never authoritative
The server keeps a disk cache of MusicBrainz, Last.fm and Wikidata responses under `server/.cache/` (gitignored). Deleting the whole folder must always be safe: the app re-fetches. Each entry records its source and fetch time. The cache holds no secrets and no Spotify tokens. When an entry's shape changes, the cache format version is bumped so old entries are thrown away, never misread. *DEC-006.*

### Nothing else is persisted yet
Any new persisted data needs a decision first: a Spotify token file, listening history, saved graphs. If the auth spec stores the Spotify refresh token on disk, that file is gitignored, lives outside `server/.cache/`, and is never logged.

## Module-boundary contracts

### The server↔client API is typed end to end
Every `/api` endpoint has its request and response types in `shared/`. The server validates incoming requests at the edge with a runtime schema; the library is chosen in Task 001. The client reaches the server **only** through its one typed API module, never through raw `fetch` scattered in components. A change to any of this moves with its docs in the same commit. See the contract-sync map in `docs/api_contracts.md` §1 (Rule 12).

## Security baseline

- **Secrets live only in `server/.env`** (gitignored). `server/.env.example` is committed with variable names and no values. Never print, log or commit a key or token.
- **Spotify account writes only when a spec says so.** Changes to Camden's playlists, saved library or follows happen only when a spec explicitly calls for them and names the scope it adds. Playback control (play, pause, skip, choosing a device) is not a "write". *DEC-007.*
- **Request the smallest set of Spotify scopes** the built features need. The current scope list lives in `docs/api_contracts.md` §2.
- **Local only.** The server binds to `127.0.0.1`. The Spotify redirect URI is `http://127.0.0.1:<port>/...`. Spotify rejects `localhost`, so it is never used as a redirect.
- **Personal use.** One Spotify Development Mode app, not distributed, no public license.

## Styling / UI

`docs/design_guide.md` is the authority for anything visual. Once it defines tokens (colors, spacing, type), components use the tokens, never raw values. The guide is empty until the first UI task fills it.

## Testing boundaries

- **Unit tests (Vitest) cover server logic:** graph building, parsing each source's responses, the rate limiter, the cache and agent tool handlers. They run against **recorded fixture responses** in `server/test/fixtures/`. **Tests never call live Spotify, MusicBrainz, Last.fm, Wikidata or Claude.**
- **Client tests cover logic only,** such as turning graph data into view elements, not pixels.
- **Camden runtime-tests the rest:** Spotify login, playback, how the graph looks and feels, and whether the in-app agent makes sensible choices. Don't unit-test Claude's decisions; test that each tool handler does the right thing with given inputs.
