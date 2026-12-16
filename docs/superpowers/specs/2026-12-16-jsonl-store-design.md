# Git-shared notes: a JSONL store for agentation-mcp

Status: awaiting approval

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
- Every note says who wrote it.
- The default SQLite store behaves exactly as before.

## Non-goals

- Login, hosted sync, or live collaboration.
- Showing authors, replies or resolved notes in the toolbar.
- Sharing layout-mode placements as visible pins. They are stored for agents only.
- Importing notes from an existing SQLite store.
- Fixing single-page-app navigation (upstream issue 228). See Known limits.

It would be a failure if a note were silently lost, or written to another
project's file.

## Approaches

1. **One file, one line per note (chosen).** Diffs show a note changing state.
   Notes added in parallel can conflict.
2. One file, one line per change. Full history, but it keeps growing, the
   current state is hard to read, and it conflicts in the same way.
3. One file per author. Parallel additions do not conflict, but resolving a
   note edits another person's file, and notes are scattered.

Option 1 was recommended. The requester moved on to authorship without
objecting, so approval of this document also confirms the choice.

## Behavior

### Turning it on

`AGENTATION_STORE=jsonl`. The file is `.agentation/annotations.jsonl` at the git
root, or in the working directory outside git. No path option for now.

If this mode cannot start, the server exits with a clear error. It never falls
back to memory. Combining it with an API key (cloud mode) is also an error.

### Author (decided by the requester)

`AGENTATION_AUTHOR` if set: an email, a name, or a made-up name. Otherwise
`git config user.name`. If neither gives a non-blank value, the server exits
and says how to set one.

The server writes this into the existing `authorId` field on every new note and
ignores any author sent by the browser. Later edits do not change it. The value
is committed, so the docs must say it will be visible to anyone with the repo.

### The file

- One JSON object per line with a stable key order, one line per note.
- `url` is stored without its origin (`/pricing`), so ports do not matter.
- Source paths inside the repo are stored relative to its root.
- `sessionId` and `_syncedTo` are not stored. Events stay in memory.
- All other note fields are kept, including any SQLite has no column for.
- Resolving or dismissing updates the line. Deleting removes it.

### Pages instead of sessions

A session ID is an encoding of the page's pathname, so it is the same on every
machine and needs no record in the file. Asking for a session on a page with no
notes returns an empty one. IDs from other stores return 404, which the
toolbar already handles by creating a session.

### Notes deleted elsewhere

The toolbar re-uploads local notes that the server lacks. IDs issued by the
server contain a hyphen; IDs made in the browser are only digits. So an upload
with a server-style ID that was synced to this page, but is not in the file, was
deleted by a pull or branch switch. The server answers with that note marked
`dismissed` and does not write it. The toolbar then drops its local copy.

### Reading, writing, merging

- Before each operation, re-read the file if it changed on disk.
- Write to a temporary file, then rename it over the original.
- If any line is invalid, including conflict markers, fail reads and writes with
  the line number. Never skip the line or overwrite the file.
- If an ID appears twice, keep the version with the newest `updatedAt` (or
  `createdAt`) and combine replies by ID. The next write removes duplicates.

The docs recommend this line, which the server does not add itself:
`.agentation/annotations.jsonl merge=union`

### One server per project

When the port is taken, the server currently logs it and continues, so the agent
would use whichever project owns the port. In JSONL mode, check that the running
server uses the same file. If not, exit and suggest another `--port`. Apply the
same check with `--mcp-only`. The health response identifies the store by a hash,
not a local path.

### Toolbar change

After creating a session, fetch its notes and merge them, as rejoining already
does. This is the only change to the public `agentation` package. Without it,
pins appear only after a second load of each page.

## Known limits

- GitHub's merge button reportedly ignores `merge=union`, so PRs where both
  sides changed notes may need a local merge.
- A union merge can bring back a deleted note if the other branch changed a
  nearby line. Resolving is safer than deleting.
- Clear, and "clear after copy", delete every note on the page for everyone.
  Git can restore notes that were committed.
- New notes from a pull appear after a page refresh. Resolved ones disappear
  within about ten seconds.
- After in-app navigation in a single-page app, pins and new notes may belong to
  the previous page until a refresh.
- Notes include text from the page, so they should not be taken on pages showing
  sensitive data.

## Tests

- Round trip, restart, and a file changed on disk by someone else.
- Duplicate lines, conflict markers, and deleted notes not returning.
- Author: env var, git name, neither, and a browser-supplied value.
- Two ports sharing one page, and a port owned by another project.
- Toolbar shows existing notes on first load.
- End to end: two clones with separate browser profiles complete the flow above.

## Left to the builder

Code structure, including how much of the in-memory store to reuse, the exact
session encoding, and error wording.
