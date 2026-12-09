# Music Explorer — DevOps Pipeline

> An operational **runbook**: what CI runs, what each guard protects, and the criteria for changing them. Anyone asking "what does CI do and why is this check failing?" should land here.

## What CI runs

`.github/workflows/ci.yaml`, on every push to `main` and every pull request.

**Current stage: placeholder (DEC-008).** No app code exists yet, so CI checks only the things that already exist:

| Step | Command | Fails the build? |
|---|---|---|
| Checkout | `actions/checkout` | yes |
| Living docs present | a shell loop: `test -f` on each Tier-1 doc + `CLAUDE.md` + `.cursor/rules/qa-role.mdc` | yes |
| Slot gate | grep for `<<` across the repo, ignoring `ADOPT-IF` markers | yes |

**Task 001 adds** (same workflow, same job, after the steps above):

| Step | Command | Fails the build? |
|---|---|---|
| Set up Node | `actions/setup-node`, pinned to the Node major version Camden uses locally (Rule 19: ask him, don't guess) | yes |
| Install | `npm ci` | yes |
| Typecheck | `npm run typecheck` | yes |
| Lint | `npm run lint` | yes |
| Test | `npm test` | yes |
| Build | `npm run build` | yes |

When Task 001 lands, this table moves up into the first one and the "placeholder" note is removed, in the same commit.

**Read-only by default.** The workflow declares `permissions: contents: read` and never requests a write token. CI needs **no secrets**: tests use recorded fixtures and never call Spotify, MusicBrainz, Last.fm, Wikidata or Claude.

## What each guard protects

- **Living docs present:** catches a rename or delete that would silently break the PM's read-first routine.
- **Slot gate:** catches an unfilled template slot (`<<…>>`) landing in the repo. `ADOPT-IF` markers are allowed on purpose; they are the written-down "revisit when X". The check builds its search pattern in a way that doesn't match the workflow file itself.
- **Typecheck** *(from Task 001)*: the `shared/` contract types disagreeing between client and server.
- **Lint** *(from Task 001)*: code-level mistakes and banned patterns.
- **Test** *(from Task 001)*: logic regressions in graph building, source parsing, the rate limiter, the cache and agent tools.
- **Build** *(from Task 001)*: code that typechecks but doesn't bundle.

No ratchets yet (if a value ever needs driving to zero, use the ratchet pattern in the `agentic-devops-training` template repo, `layer-b2/ratchet.scaffold.md`).

## Soft checks and the promotion criterion

A check that will produce false positives on day one starts as a **non-blocking reminder** (warns, doesn't fail), or it gets disabled on day two. **Promote it to a hard failure only after it has run clean across real merged PRs.**

Current soft checks: none.

## The drift-detecting agent — deliberately constrained

A documentation drift-detector may be added later. Its rules are fixed **in advance**:

1. **It drafts; a human approves.** It opens a pull request. It **never commits to `main`**, never pushes and never merges. This is why CI requests no write token.
2. **Auto-written, unverified docs are worse than missing docs.** Generated prose never lands without a human reading it first.
