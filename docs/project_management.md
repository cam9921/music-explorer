# Music Explorer — Project Management

> Holds the workflow specifics and the **task index**. The task-spec *format* lives in `checklists/spec-authoring.checklist.md`; this doc holds the index of tasks and its row format.

## Task-spec format

Every task gets a spec at `docs/tasks/task_<ID>_<slug>.md` (IDs are three digits: `001`, `002`, …), with six sections, before any coding-agent command. See `checklists/spec-authoring.checklist.md`.

## Coding-agent command format

Camden runs this in a terminal at `C:\dev\music-explorer`:

```
claude "Read docs/tasks/task_<ID>_<slug>.md in full before writing any code.
[2–4 sentence summary of what to implement, which files, key constraints.]
Secrets and outside calls stay in server/ — the browser never holds an API key. Never change Camden's Spotify account unless this spec says so. Tests never call live services. Build with npm run build when done."
```

## The task index

**Row format (enforce it; a readable index is a usable index):**

- One row per task **for its whole lifecycle**. Status changes **edit the existing row in place**; never append a duplicate.
- Leading status symbol from a fixed set: ✅ complete · 🟡 in progress · 🔴 not started · ❄️ deferred.
- Title: aim for ≤8 words, never more than 12; a single em-dash separator; no bold in the title cell.
- Date in the Verified column when complete.

| Status | ID | Title | Verified |
|---|---|---|---|
| — | — | *(no tasks yet; Task 001 is the first row)* | — |

## Queued / not-yet-specced items

The near-term queue (the longer list is `docs/backlog.md`):

1. **001 — App scaffold + real CI.** Workspaces, a "hello" page served through the server, typecheck/lint/test/build, and CI extended to run them.
