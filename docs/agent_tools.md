# Music Explorer — In-App Agent Tools

> Tier 2 authority for the **in-app agent's tool suite**: the tools the Claude-powered chat panel uses to play, search and redraw the graph. Read before any agent tool or system-prompt work. Changes here move with their code in the same commit (`docs/api_contracts.md` §1).

## Rules for every tool

- **Grouped by capability (Rule 17).** One tool per kind of user intent, not entity-level catch-alls with many optional fields.
- **Server-side only (DEC-005).** Tools run in `server/`; the agent has no other way to act.
- **Report the effect, not the request.** A tool result says what actually happened (playback started, N connections found), checked after the fact, never "requested OK".
- **Writes are gated (DEC-007).** No tool changes Camden's Spotify account unless a spec adds it explicitly.

## Intended capability groups (from the product description; not yet specced)

| Intent | Example request | Likely tool |
|---|---|---|
| Play something | "play The Kinks" | play |
| Explore from what's playing | "explore connections" | explore |
| Find music by style / era / place | "show me British pop rock from the 1960s" | find music |
| Influence queries | "show me music from this year influenced by The Kinks" | find influenced |

These are a starting sketch; each tool's name, input schema and result shape get fixed in the spec that builds it.

## Tool definitions

*(none yet)*
