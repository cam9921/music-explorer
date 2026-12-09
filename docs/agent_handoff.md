# Music Explorer — Agent Handoff

> **Always current; updated every turn, not at end of session.** The first thing every agent reads.

## Read me first in any new session

Mandatory before responding to Camden:

1. This file: the state of play.
2. `docs/completed_development.md`, *most recent entries only*: what just shipped.
3. `docs/project_management.md` task table: live task status.
4. `docs/bug_log.md`: active bugs and traps.
5. `docs/backlog.md`: prioritized "what's next".

Then read what's relevant per the Tier-1/Tier-2 list in the project instructions.

## Current state

**Setup in progress (2026-12-09).** The workflow template has been instantiated: Layer B2 (architecture facts, authority index, contract-sync map), the Layer A living docs, `CLAUDE.md`, `.cursor/rules/qa-role.mdc` and a placeholder CI workflow are written. No app code exists yet. Nothing in flight.

The blank template sources were removed (copies remain in the `agentic-devops-training` repo); `teaching/` and `diagrams/` were kept for the workshop. The slot gate is clean. Still open before the first sprint: Camden places `.github/workflows/ci.yml` (remote tools can't write workflow files), pastes two pointer fixes into the Project instructions (already applied to the mirror), and repoints `origin` to the new private repo (DEC-011).

## Immediate next steps

1. Finish setup: CI file placed, Project-instructions pointers pasted, new GitHub repo + `origin` repointed, first commit pushed and CI green.
2. Spec **Task 001 — app scaffold + real CI** (see `docs/backlog.md`).

## Architecture authorities by area (read the one you're touching)

One area, one authority doc. Read it **before** speccing and cite it in the spec (Rule 3).

| Area | Authority doc | Read when |
|---|---|---|
| Hard constraints (everything) | `docs/architecture-facts.md` | every spec |
| Outside data sources + server↔client API | `docs/api_contracts.md` | any Spotify / MusicBrainz / Last.fm / Wikidata / Claude call, any `/api` change, any env var |
| Contract changes | `docs/api_contracts.md` §1 (contract-sync map) | any change to a type, endpoint, tool schema or cache shape |
| In-app agent tools | `docs/agent_tools.md` | any agent tool or system-prompt work |
| UI, visual design, graph presentation | `docs/design_guide.md` | any UI or graph-appearance work |
| Lookup cache | `docs/architecture-facts.md` (Persistence) + `docs/api_contracts.md` §8 | any cache work |
| Architectural decisions | `docs/decision-log.md` | before touching any area a DEC governs |
| CI and checks | `docs/devops_pipeline.md` | any CI or check change |
| Branch / PR loop | `docs/development_workflow.md` | process questions |

## Standing notes

- **Keep the instructions mirror in sync.** The canonical project instructions live in the Claude Project; a git-tracked mirror lives at `docs/claude_project_instructions.md`. When the instructions change, rewrite the mirror in the same turn and bump its "last synced" date. If the two diverge, the Project copy wins.
- **No repo doc is attached to the Claude Project.** Every living doc is read on demand from the repo, so it can't go stale.
- **Explain as we go.** Camden is a control systems engineer, not a software developer. Each spec and close-out says, in plain terms, what the task builds and why.
- **Spotify changes underneath us.** Development Mode lost several endpoints in Nov 2024 and Feb 2026. Check the current docs before relying on any Spotify endpoint (DEC-004); don't trust tutorials.
