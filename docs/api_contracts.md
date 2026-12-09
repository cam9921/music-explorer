# Music Explorer — API Contracts

> Tier 2 authority for **data sources and API contracts**: Spotify, MusicBrainz, Last.fm, Wikidata, Claude, and our own server↔client API. Read before speccing any outside call or any `/api` change. Hard rules are in `docs/architecture-facts.md`; this doc holds the details and the contract-sync map.

## 1. Contract-sync map (Rule 12)

Stale contract docs mean broken code at the boundary, far from the change. So **a contract, its types, its validation and its doc all change in one commit.** A spec that changes a contract lists every required doc edit, so the coding agent makes them alongside the code. The review agent flags a diff that changes a contract with no matching doc change.

When a spec changes **X**, it must also update **Y**, in the same commit:

| Change | Must also update (same commit) |
|---|---|
| A `/api` endpoint is added, removed or changed | its request/response types in `shared/` + its server validation schema + the client's typed API module + §7 below |
| A type in `shared/` | every consumer in `client/` and `server/` + §7 below |
| An in-app agent tool (name, input schema or result shape) | the tool definition in `server/` + `docs/agent_tools.md` + the tool list in the agent's system prompt |
| A newly relied-on outside endpoint or response field (Spotify, MusicBrainz, Last.fm, Wikidata, Claude) | that source's section below + a recorded fixture in `server/test/fixtures/` |
| The Spotify scope list | §2 scope table (+ a reference to DEC-007 if it is a write scope) |
| The lookup-cache entry shape | §8 below + the cache format version bump |
| A new or renamed environment variable | `server/.env.example` + §9 below |

## 2. Spotify (login, search, playback only — DEC-004)

- **Check before relying.** Before a spec uses any Spotify endpoint or field, check Spotify's current Web API reference and record the date and link in the spec.
- **Development Mode limits (Feb 2026):** the app owner needs Spotify Premium, each developer gets one Development Mode client ID, and each client ID allows up to five authorized users.
- **Auth:** Authorization Code flow, run by the server; the client secret never leaves `server/`. The redirect URI must be a loopback IP literal, `http://127.0.0.1:<port>/<path>`, because Spotify rejects `localhost`. The exact path is fixed in the auth spec.
- **Web Playback SDK:** runs in the browser and needs a Premium account and an access token. The browser gets that token from the server only (DEC-005).

**Scope table** (request only what the built features need; add rows when a spec adds a scope):

| Scope | Why | Write? | Added by |
|---|---|---|---|
| *(none yet; the auth task adds the first)* | | | |

## 3. MusicBrainz

- API root `https://musicbrainz.org/ws/2/`, JSON via `fmt=json`. No API key.
- **At most 1 request/second, through the one shared server client.** Send `User-Agent: MusicExplorer/<version> ( <MB_CONTACT> )`. A 503 means slow down: back off and retry.
- Endpoints relied on: *(none yet; list them here as specs adopt them)*.

## 4. Last.fm

- Needs an API key (`LASTFM_API_KEY`, server only). Accepts MBIDs for artist lookups.
- Endpoints relied on: *(none yet)*.

## 5. Wikidata

- SPARQL endpoint `https://query.wikidata.org/sparql`. Send an identifying User-Agent, as Wikimedia's policy asks. Properties of interest: P434 (MusicBrainz artist ID), P1902 (Spotify artist ID), influence and genre properties (to be confirmed in the spec that uses them).
- Queries relied on: *(none yet)*.

## 6. Claude API (in-app agent)

- Anthropic SDK, called from `server/` only. Key in `ANTHROPIC_API_KEY`.
- The model, tool-use loop and system prompt are fixed in the in-app agent spec; tools are in `docs/agent_tools.md`.

## 7. Server ↔ client API (`/api/*`)

Types live in `shared/`. The server validates at the edge; the client calls through its one typed API module.

| Method | Path | Request type | Response type | Purpose | Added by |
|---|---|---|---|---|---|
| *(none yet; Task 001 adds the first, e.g. a health check)* | | | | | |

## 8. Lookup cache (DEC-006)

- Location `server/.cache/` (gitignored); always safe to delete.
- Entry shape and format version: *(fixed in the spec that builds the cache)*.

## 9. Environment variables (`server/.env`, never committed)

| Variable | Used by | Notes |
|---|---|---|
| `SPOTIFY_CLIENT_ID` | Spotify auth | from the Spotify developer dashboard |
| `SPOTIFY_CLIENT_SECRET` | Spotify auth | secret |
| `ANTHROPIC_API_KEY` | in-app agent | secret |
| `LASTFM_API_KEY` | Last.fm client | secret |
| `MB_CONTACT` | MusicBrainz User-Agent | Camden's email or repo URL |

*(Planned. Each variable becomes real when the spec that uses it lands, with `server/.env.example` updated in the same commit.)*
