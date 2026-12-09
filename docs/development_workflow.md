# Music Explorer — Development Workflow

> **Why this exists:** CI can only protect the main branch if it runs **before** code lands. That is the whole reason for pull requests here. Branch protection, required approvals and review ceremony are deliberately skipped on this solo repo.

## 1. The loop

```
 1. Task spec written      → docs/tasks/task_<ID>_<slug>.md       (PM)
 2. Branch cut             → git checkout -b <ID>-<slug>           (Camden)
 3. Coding agent implements → code + user-docs in the same commit  (Claude Code)
 4. Review agent QA        → typecheck/lint/test + diff vs. acceptance criteria (Cursor)
 5. PM verifies (Rule 7)   → reads the actual changed files
 6. Camden runtime-tests   → restart npm run dev / hard-reload first if needed (Rule 14)
 7. PM close-out (Rule 16) → task-index row, bug log, completed-dev, handoff — one turn
 8. Commit + push branch   → all of the above, one branch
 9. Open PR                → CI runs (see docs/devops_pipeline.md)
10. CI green → self-merge  → squash, delete branch
```

**Steps 5–7 happen on the branch, before the PR.** The PM's living-doc edits are **part of the task's commit**, not a separate push. A task whose code merged without its close-out is the failure Rule 16 exists to prevent.

**Step 6 gates step 7.** Don't write "human-verified" into a close-out before Camden has verified.

## 2. Branch naming

`<TASK-ID>-<short-slug>`, lowercase, e.g. `001-app-scaffold`. One task per branch; a `-fix1` gets its own branch and PR.

## 3. Commit messages

```
<TASK-ID>: <what changed, imperative, ≤72 chars>

<optional body: why, not what; the spec already says what>
```

Squash on merge; the squashed message is the one that lasts.

## 4. The pull request

The title mirrors the commit. Body template:

```markdown
**Spec:** docs/tasks/task_<ID>_<slug>.md

## What changed
<2–4 sentences.>

## User-facing impact
<One line. "None." is valid. If Camden would notice anything, name it AND the
 user-docs updated in this same PR. Same sentence that goes in the close-out entry.>

## Verification
- [ ] PM Rule-7 verified against the actual changed files
- [ ] Camden runtime-tested (restarted / reloaded first — Rule 14)
- [ ] Close-out landed: task-index row, bug log (if applicable), completed-dev, handoff
- [ ] Rule 12: contract docs updated in this PR, or N/A
- [ ] Rule 18: user-docs updated in this PR, or "None." justified above
```

## 5. What CI checks

See `docs/devops_pipeline.md` for the authoritative list.

## 6. Invariants a PR does not soften

- Secrets and outside-service calls stay in `server/`; the browser never holds an API key (DEC-005).
- Never print, log or commit a key or token; `server/.env` is never committed.
- Never change Camden's Spotify account (playlists, library, follows) unless the spec says so (DEC-007).
- Tests never call live services; they use recorded fixtures.
- Contract docs move in the same commit (Rule 12). User-docs move in the same commit (Rule 18).
- Restart or reload before runtime-verifying (Rule 14).

## 7. Merging

**Squash and merge. Delete the branch.** Self-merge is fine: the reviewer of record is the review agent plus Camden's runtime test. Once CI has been green for a while, enable **"require status checks to pass before merging"** on `main`. It turns CI from advice into a gate and can't lock you out.

## 8. When to skip the PR

Rarely, and consciously. **Never** for anything the coding agent wrote. **Acceptable** for a PM-only living-doc correction with no code. **Not acceptable** for user-docs. If you push straight to main, CI still runs on the push; it just tells you afterwards.
