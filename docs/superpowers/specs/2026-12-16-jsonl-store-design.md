# Git-shared notes: a JSONL store for agentation-mcp

Status: approved 2026-12-16, with the prune command added at approval

## Why

Technically capable people and their agents should be able to review each
other's running work using only git. The intended flow:

1. An engineer builds something, pushes a branch, and asks for a second opinion.
2. A reviewer (engineer or technical designer) pulls it, runs the dev server,
   adds notes on the page, and opens a PR containing those notes.
3. The engineer, or their agent, sees the notes as pins, fixes or resolves
   them, and commits the result.

## Goals

- Notes live in one file in the repo that is readable in a PR diff.
- After a pull, everyone sees the same open notes as pins, whatever port they use.
- Every change says who made it, and no change erases an earlier one.
- The default SQLite store behaves exactly as before.

## Non-goals

- Login, hosted sync, or live collaboration.
- Showing authors, replies or resolved notes in the toolbar, or reopening notes
  there. A read-only report of all notes is the likely next step.
- A setup dialog on the page.
- Sharing layout-mode placements as visible pins. They are stored for agents only.
- Importing a SQLite store. Notes still held in a browser may be uploaded.
- Fixing single-page-app navigation (upstream issue 228). See Known limits.

It would be a failure if a note were silently lost, or written to another
project's file.

## Approaches

1. One file, one line per note, rewritten in place. Compact, but edits and
   deletes lose history, and a merge can bring back a deleted note.
2. **One append-only file, one line per change (chosen by the requester).**
   Deletes are recorded, history is kept, and merges only combine additions. The
   file keeps growing, and a note's current state comes from several lines.
3. One file per author. Parallel additions do not conflict, but notes are
   scattered across files.

## Behavior

### Turning it on

`AGENTATION_STORE=jsonl`. The file is `.agentation/annotations.jsonl` in the
project root, not the git root (decided by the requester). The project root is the
nearest folder with a `package.json`, searching up from where the server starts,
or the starting folder if there is none. In a monorepo, each app therefore has its
own file. The server logs the full path at startup. No path option for now.

If this mode cannot start, the server exits with a clear error. It never falls
back to memory. Combining it with an API key (cloud mode) is also an error.

### Author (decided by the requester)

`AGENTATION_AUTHOR` if set: an email, a name, or a made-up name. Otherwise
`git config user.name`. If neither gives a non-blank value, the server exits
and says how to set one.

The server writes this as `by` on every line and ignores any author sent by the
browser. The author of the `add` line becomes the note's existing `authorId`
field. The value is committed, so the docs must say it will be visible to anyone with the repo.

### The file (append-only, decided by the requester)

The server only adds lines. It never edits, removes or reorders them. The only
thing that removes lines is the prune command, which a person runs.

```jsonl
{"id":"n_m1x-a","at":"2026-12-16T10:00:00Z","by":"Sam","op":"add","note":{"url":"/pricing","comment":"CTA is too low","element":"button"}}
{"id":"n_m1x-a","at":"2026-12-16T11:00:00Z","by":"Alex","op":"update","set":{"status":"resolved","resolvedBy":"agent"}}
{"id":"n_m1x-b","at":"2026-12-16T11:05:00Z","by":"Alex","op":"delete"}
```

- `add` holds the whole note, `update` only the changed fields, `reply` one
  message, and `delete` nothing more. Every line says who made the change.
- Current state: start from a note's `add` line, then apply its other lines in
  `at` order. Exact duplicate lines have no effect.
- A deleted note stays deleted, even if another branch edited it later.
- `url` is stored without its origin (`/pricing`), so ports do not matter.
- Absolute source paths are stored relative to the project root.
- `sessionId` and `_syncedTo` are not stored. Events are sent live, not saved.
- All other note fields are kept, including any SQLite has no column for.

Delete, resolve and archive map to what exists today. The toolbar's delete and
Clear both write `delete`, because the server cannot tell them apart. Resolving
sets `resolved`. Archiving is the existing `dismissed` status, so there is no new
public status. All three hide the pin and keep the note in the file.

### Pages instead of sessions

A session ID is an encoding of the page's pathname, so it is the same on every
machine and needs no record in the file. Asking for a session on a page with no
notes returns an empty one. IDs from other stores return 404, which the
toolbar already handles by creating a session.

### Notes deleted elsewhere

The toolbar re-uploads local notes that the server lacks. Note IDs issued by this
store start with `n_`, which no browser or SQLite ID does. So an uploaded note with
an `n_` ID that is not open on that page was deleted, pruned, or left behind by a
branch switch. The server answers with that note marked `dismissed` and writes
nothing. The toolbar then drops its local copy. Uploads with any other ID,
including notes left in the browser from SQLite, are added as new notes.

### Reading, writing, merging

- Before each operation, re-read the file if it changed on disk.
- Append each change as one complete line.
- If any line is invalid, including conflict markers, fail reads and writes with
  the line number. Never skip the line or write to the file.

This line belongs in a `.gitattributes` file in the project root. `init` adds it and
the docs show it; the server never does: `.agentation/annotations.jsonl merge=union`. It keeps both sides'
additions, which is always correct for this file.

### Pruning (requested at approval)

`agentation-mcp prune [--days 30]` trims old finished notes from the project's
file.

- A note is removed when it is resolved, dismissed or deleted, and its last change
  is more than `--days` days old. `--days 0` removes every finished note.
- All of that note's lines go together. Open notes are never removed, whatever
  their age, and every remaining line is kept byte for byte, in order.
- It prints how many notes were removed and kept. The result is an ordinary git
  change to review and commit; there is no automatic pruning.
- It refuses to run on a file with invalid lines. It writes a temporary file and
  renames it, or stops and asks to be run again if the file changed meanwhile.
- A branch that predates the prune can merge back some lines of a pruned note.
  Lines whose note has no `add` line are therefore ignored, not treated as
  invalid, and the next prune removes them.
- Browsers holding a pruned note drop it, as in "Notes deleted elsewhere".

### Project names in the endpoint (decided by the requester)

In JSONL mode the server answers under its project's name:
`http://localhost:4747/web`, where `web` is `name` in the project root's
`package.json`. Scoped names work as they are (`/@acme/web`). Without a name, use
the folder name. The server prints the full endpoint at startup, and the page uses
it as `endpoint`. SQLite mode keeps its current addresses.

- A request for anything else gets a 409 saying which project the port serves and
  how to fix it. Plain `/health` still works, for the `doctor` command.
- At startup, if the port is serving a different project, or is not in JSONL mode,
  the server exits with that message. `--mcp-only` makes the same check, but
  continues if nothing is listening yet.
- If the port already serves the same name, log that another copy of the project
  may be running and will receive the notes, then continue as today. Telling clones
  and worktrees apart is not a goal.
- The agent's tools use the named address, so a mismatch fails with the same message.
- The page keeps rejected notes in the browser and uploads them once the right
  server is running.

### Setup and doctor

`agentation-mcp init` asks `Share notes with your team through git? [y/N]`. No keeps
today's behavior. Yes:

- registers the server in the project's `.mcp.json` with `AGENTATION_STORE=jsonl`,
  through `claude mcp add --scope project`, so teammates get it by pulling;
- adds the merge rule to the project root's `.gitattributes`, once;
- prints the name notes will be signed with, how to change it, and the endpoint.
  The name is personal, so it is never written to a shared file.

`agentation-mcp doctor` uses JSONL checks when `AGENTATION_STORE=jsonl` is set in the
environment or in the project's `.mcp.json`. It reports the notes file, author and
named endpoint instead of SQLite.

### Toolbar changes

1. After creating a session, fetch its notes and merge them, as rejoining already
   does. Without this, pins appear only after a second load of each page.
2. When the server refuses to create a session, include its message in the console
   warning, so a project conflict is explained.

These are the only changes to the public `agentation` package.

## Known limits

- GitHub's merge button reportedly ignores `merge=union`, so PRs where both
  sides added lines may need a local merge.
- Clear, and "clear after copy", mark every note on the page deleted for
  everyone. The text stays in the file, but there is no undo in the toolbar.
- Deleting does not remove a note's text from the file or from git history.
- The file grows until someone runs prune. Pruned notes remain in git history
  only if they were committed first.
- Changes are ordered by each machine's clock, so a wrong clock can misorder two
  edits to the same field.
- New notes from a pull appear, and deleted ones disappear, after a page refresh.
  Resolved and dismissed ones disappear within about ten seconds.
- Two projects can run at once only on different ports.
- Missed events are not replayed after a reconnect (`Last-Event-ID`), and the
  `?domain=` event filter matches nothing, because the file stores no host names.
- Notes in someone else's PR are untrusted input to your agent. Read them before
  letting an agent act on them.
- After in-app navigation in a single-page app, pins and new notes may belong to
  the previous page until a refresh.
- Notes include text from the page, so they should not be taken on pages showing
  sensitive data.

## Tests

- Round trip, restart, and a file changed on disk by someone else.
- Existing bytes never change after any operation.
- A real `union` merge of two branches, including delete on one and edit on the
  other; conflict markers; deleted notes not returning.
- Author: env var, git name, neither, and a browser-supplied value.
- Prune: age cutoff, open notes kept, remaining bytes unchanged, invalid file
  refused, and a merge that brings back part of a pruned note.
- Project root: started in a subfolder, in a monorepo app, and without a
  `package.json`.
- Two ports sharing one page; a port serving another project, the same project,
  and SQLite mode; scoped and missing project names.
- Setup: answering yes and no, running it twice, and `doctor` in both modes.
- Toolbar shows existing notes on first load.
- End to end: two clones with separate browser profiles complete the flow above.

## Left to the builder

Code structure, including how much of the in-memory store to reuse, the exact
session encoding, and error wording.
