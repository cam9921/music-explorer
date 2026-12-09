# CLAUDE.md — Music Explorer coding-agent invariants

> Minimal on purpose: invariants only. Task-specific detail is in the task spec you're pointed at.

## Non-negotiable

- **Never read out, print, log, write, delete or reset Camden's secrets or account data.** This includes `server/.env` and any Spotify token file; you may create and edit `server/.env.example` (names only, never values). It also includes Camden's Spotify account: never change playlists, saved library or follows unless the spec explicitly says so (DEC-007). The only data files you may create or edit are the recorded test fixtures under `server/test/fixtures/`. The lookup cache under `server/.cache/` is disposable runtime data, not a fixture.
- **Read the task spec named in the command, in full, before writing any code.**
- **Build with `npm run build` when done**, and run `npm run typecheck`, `npm run lint` and `npm test` once they exist (Task 001 creates them).

## Architecture invariants (enforce in every change)

The hard constraints live in `docs/architecture-facts.md`; read them and treat them as binding. The ones you will break most easily if you forget:

- **Secrets and outside calls stay in `server/`.** `client/` never holds an API key, a client secret or a refresh token, and never calls MusicBrainz, Last.fm, Wikidata or Claude directly. The browser gets only a short-lived Spotify access token, for the Web Playback SDK. **No exceptions.**
- **One client module per outside service.** No ad-hoc `fetch` to an outside host from feature code. MusicBrainz goes through the shared queued client: at most 1 request/second, with the identifying User-Agent.
- **Typed end to end at the server↔client boundary.** Request/response types live in `shared/`; the server validates at the edge; the client calls only through its typed API module. A contract change updates `docs/api_contracts.md` in the same commit, as the spec will list.
- **Spotify is for login, search and playback only.** Relationship data comes from MusicBrainz, Last.fm and Wikidata. Use only the Spotify endpoints the spec names; many endpoints in older tutorials no longer work for this app.
- **The cache is derived.** Never treat `server/.cache/` as the source of truth; code must work when the cache is empty.
- **Tests never call live services.** Use recorded fixtures.

## Traps that bite the coding agent specifically

- **A grep that finds nothing is not evidence of absence until the grep itself is validated.** Search terms can miss TypeScript path aliases, re-exports and names built at runtime, and `shared/` code may be imported under a workspace package name rather than a relative path. Prove the search matches something you know exists before trusting an empty result.
- **Spotify's redirect URI must use `127.0.0.1`, never `localhost`.** A login flow can build, typecheck and pass every test, then fail only in the browser with "invalid/insecure redirect URI". The dev server, the server callback and the dashboard registration must all use the same `http://127.0.0.1:<port>/<path>`. The tell: actually log in.

## What stays out of this file

Per-task constraints, file lists and acceptance criteria are in the spec. Standing rules the PM enforces (close-out, contract-sync) are the PM's job. Your job: implement the spec, honor the invariants above, build clean.
