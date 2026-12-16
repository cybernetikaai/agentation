# JSONL Note Store Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let people and agents share page notes through git, using an append-only JSONL file written by `agentation-mcp`.

**Architecture:** A pure module parses and replays the log. A new `AFSStore` implementation sits on top of it, chosen by `AGENTATION_STORE=jsonl`. The HTTP server and MCP tools check that they use the same file, and the toolbar loads existing notes when it creates a session.

**Tech Stack:** TypeScript, Node >= 20 built-ins, `node:test` (mcp), Vitest (package). No new dependencies.

**Spec:** `docs/superpowers/specs/2026-12-16-jsonl-store-design.md`

## Global Constraints

- File: `<project root>/.agentation/annotations.jsonl`. Project root: nearest folder with a `package.json`, searching up from the working directory, else the working directory.
- Author: `AGENTATION_AUTHOR`, else `git config user.name`; blank counts as missing; neither means the server exits with instructions.
- Only `prune` may remove lines. Nothing else edits, removes or reorders them.
- JSONL mode never falls back to memory. SQLite stays the default and behaves as before.
- Invalid line: fail with its line number; never skip it or write to the file.
- The `agentation` package changes only as described in Task 5.
- pnpm may not be on PATH; `npx -y pnpm@9` works. Run `mcp` tests with `pnpm test` in `mcp/`, toolbar tests with `pnpm test` in `package/`. Baseline: 52 and 297 passing.
- End commit messages with the session's attribution trailer.

## Review Focus

1. The file has Windows line endings or no final newline: notes load, and the next append starts on its own line. (Task 1, Task 2)
2. The file cannot be written: the request fails and the note is not reported as saved, so the browser keeps its copy. (Task 2)
3. The browser holds notes from SQLite: they are added, not dropped. (Task 2)
4. Two servers on the same file: each sees the other's lines, and neither erases them. (Task 2)
5. The local clock is behind a teammate's: your new edit still wins over the earlier one. (Task 2)

## Files

| File | Responsibility |
|---|---|
| Create `mcp/src/server/jsonl-log.ts` | Entry types, parse, replay, prune calculation. Pure, no I/O |
| Create `mcp/src/server/jsonl-project.ts` | Project root, file path, author, store ID |
| Create `mcp/src/server/event-history.ts` | Bounded event history, moved out of `store.ts` |
| Create `mcp/src/server/jsonl.ts` | The `AFSStore` implementation and `pruneFile` |
| Modify `mcp/src/server/store.ts` | Select the store; use `event-history.ts` |
| Modify `mcp/src/server/http.ts`, `mcp.ts`, `mcp/src/cli.ts` | Startup checks, health ID, tool check, prune command |
| Modify `mcp/test/entry.ts`, `mcp/test/store-adapter.ts` | Expose new modules to tests |
| Modify `package/src/components/page-toolbar-css/index.tsx` | Load existing notes on session creation |

---

### Task 1: Log format and project lookup

**Files:**
- Create: `mcp/src/server/jsonl-log.ts`, `mcp/src/server/jsonl-project.ts`
- Modify: `mcp/test/entry.ts` (export both modules)
- Test: `mcp/test/jsonl-log.test.cjs`

**Interfaces:**
- Produces, in `jsonl-log.ts`:
  ```ts
  type LogEntry = { id: string; at: string; by: string } & (
    | { op: "add"; note: Partial<Annotation> }
    | { op: "update"; set: Partial<Annotation> }
    | { op: "reply"; message: ThreadMessage }
    | { op: "delete" });
  type LoggedNote = { annotation: Annotation; deleted: boolean; lastAt: string };
  parseLog(text: string): LogEntry[]
  replayLog(entries: LogEntry[]): Map<string, LoggedNote>
  ```
- Produces, in `jsonl-project.ts`:
  ```ts
  findProjectRoot(cwd?: string): string
  notesFile(cwd?: string): string
  storeId(file: string): string            // first 16 hex chars of SHA-256 of the path
  resolveAuthor(cwd?: string): string      // throws if none
  ```

- [ ] **Step 1: Write failing parse and replay tests**

  Use a helper that builds lines from objects. Cover:
  - `replays add, update and reply`: after add(`comment:"a"`), update(`comment:"b"`), reply(`content:"ok"`): comment is `"b"`, `thread.length` is 1, `authorId` is the add line's `by`, `createdAt` is its `at`, `updatedAt` is the last line's `at`, and `status` is `"pending"`.
  - `file order does not matter`: the same entries reversed give a deepEqual result.
  - `duplicate lines have no effect`: every line twice, including the reply, gives a deepEqual result.
  - `a deleted note stays deleted`: delete at 10:00 then update at 11:00 gives `deleted === true`.
  - `lines without an add are ignored`: a lone update gives `map.size === 0`.
  - `accepts CRLF, blank lines and no final newline`: `parseLog` returns every entry.
  - `reports the invalid line`: line 2 as each of `<<<<<<< HEAD`, `{"id":`, `{}`, `null`, and an entry whose `op` is `"x"` throws, matching `/line 2/`.

- [ ] **Step 2: Write failing project tests** (temporary directories, real `git init`)

  - Started in `app/src` with `app/package.json` and a root `package.json`: the root is `app`.
  - No `package.json`: the root is the starting folder. Compare real paths, because macOS temp folders are symlinks.
  - `AGENTATION_AUTHOR=" Sam "` gives `"Sam"`. When it is blank, the repo's `user.name` is used.
  - With neither (set `GIT_CONFIG_GLOBAL=/dev/null` and `GIT_CONFIG_NOSYSTEM=1`), it throws, matching `/AGENTATION_AUTHOR/`.

- [ ] **Step 3: Run `pnpm test` in `mcp/`.** Expected: new tests fail because the exports are missing.

- [ ] **Step 4: Implement both modules**

  Validate that `id`, `at` (a parseable date) and `by` are present and that each `op` has its own field. Replay by dropping exact duplicate entries, grouping by ID, applying `add` first, then sorting the rest by `at` with ties in file order. Add replies only once per message ID. Resolve the working directory with `realpathSync`. Run git through `execFileSync`, never a shell.

- [ ] **Step 5: Run `pnpm test` in `mcp/`.** Expected: all pass.

- [ ] **Step 6: Commit** `feat(mcp): parse and replay the JSONL note log`

---

### Task 2: The JSONL store

**Files:**
- Create: `mcp/src/server/event-history.ts`, `mcp/src/server/jsonl.ts`
- Modify: `mcp/src/server/store.ts`, `mcp/test/entry.ts`
- Test: `mcp/test/jsonl-store.test.cjs`

**Interfaces:**
- Consumes: everything Task 1 produces.
- Produces:
  ```ts
  createEventHistory(): { add(e: AFSEvent): void; since(sessionId: string, sequence: number): AFSEvent[]; close(): void }
  createJsonlStore(options?: { cwd?: string }): AFSStore
  pageSessionId(url: string): string       // "p_" + base64url(pathname)
  ```
  `getStore()` returns this store when `AGENTATION_STORE` is `jsonl`.

- [ ] **Step 1: Move the event history** out of `createMemoryStore` into `createEventHistory`, keeping its environment variables and limits. Run `pnpm test`; the existing retention tests still pass.

- [ ] **Step 2: Write failing store tests**

  Each uses a temporary project with a `package.json` and `AGENTATION_AUTHOR=Sam`.
  - `same page, same session`: URLs `http://localhost:3000/pricing?x=1` and `http://localhost:5173/pricing` give the same session ID. Getting it from a new store instance returns `annotations: []`. Getting `"abc-123"` returns `undefined`.
  - `only appends`: after add, update, resolve, reply and delete, the file's earlier contents are a prefix of its new contents at every step, with one new line each time.
  - `keeps all fields`: `elementBoundingBoxes` survives a reload. `_syncedTo` and `sessionId` are absent from the raw line. `url` is `/pricing?x=1`. A posted `authorId:"Mallory"` is stored as `Sam`.
  - `relative source paths`: an existing file `<root>/src/A.tsx:4:2` is stored as `src/A.tsx:4:2`. `/src/A.tsx:4`, which does not exist on disk, is unchanged.
  - `update records only changes`: setting the current comment adds no line. `id`, `sessionId`, `authorId`, `createdAt` and `_syncedTo` in an update are ignored.
  - `notes belong to their own page`: a note posted to the `/a` session with `url` `/b` appears under `/b` only.
  - `does not restore removed notes`: re-adding a deleted `n_` note, or an unknown `n_` ID, returns `status: "dismissed"` with that ID and leaves the file unchanged. Re-adding one that is open on that page returns it unchanged.
  - `accepts notes from other stores`: adding a note with ID `m1abc-x1y2z3` and a `_syncedTo` value creates a new `n_` note.
  - `two stores share a file`: A and B each add a note, and both then list two.
  - `a slow clock still wins`: with a teammate's update dated one hour ahead, a local update changes the result.
  - `no final newline`: the next append still gives two valid lines.
  - `write failure`: with `.agentation` as a regular file, `addAnnotation` throws.
  - `invalid file`: with a conflict marker, `createSession`, `getSessionWithAnnotations` and `addAnnotation` all throw, and the file is unchanged.
  - `deleted notes are hidden` from get, list, pending and session results. `listSessions` returns only pages that have notes.
  - `getStore never falls back`: in a child process with no author, `getStore()` throws.

- [ ] **Step 3: Run `pnpm test` in `mcp/`.** Expected: new tests fail because `createJsonlStore` is missing.

- [ ] **Step 4: Implement the store**

  - Read the file on every operation and replay it only when its text differs from the last read. A missing file is empty.
  - Write with one `appendFileSync` call, creating the folder first. Start with a newline if the file does not end in one.
  - Use `at = max(now, the note's lastAt)`, plus 1 ms when equal.
  - Emit the same events as the memory store, only after the write succeeds.
  - `updateSessionStatus` returns the session with the new status and emits its event, but is not saved. Nothing in the HTTP API calls it.
  - In `store.ts`, handle `jsonl` before the SQLite `try` block and log the file's full path. Import it statically, because it has no native dependency.

- [ ] **Step 5: Run `pnpm test` in `mcp/`.** Expected: all pass.

- [ ] **Step 6: Commit** `feat(mcp): add an append-only JSONL store`

---

### Task 3: Startup and same-project checks

**Files:**
- Modify: `mcp/src/server/http.ts`, `mcp/src/server/mcp.ts`, `mcp/src/cli.ts`, `mcp/src/server/index.ts`, `mcp/test/store-adapter.ts`
- Test: `mcp/test/jsonl-server.test.cjs`

**Interfaces:**
- Consumes: `notesFile`, `storeId`, `getStore`.
- Produces: `/health` includes `store: string` in JSONL mode only. `assertSameStore(baseUrl: string): Promise<void>`, exported from `jsonl-project.ts`.

- [ ] **Step 1: Let the test build use the real store.** In `store-adapter.ts`, use `getStore()` when `AGENTATION_STORE` is `jsonl`, else the disposable SQLite store. Export `getStore`.

- [ ] **Step 2: Write failing tests** that spawn `.test-dist/cli-review.js server` with a temporary project as its working directory

  - `health identifies the store`: `/health` has a 16-character `store` value and does not contain the project path. In SQLite mode there is no `store` key.
  - `exits without an author`: exit code 1 and stderr matching `/AGENTATION_AUTHOR/`.
  - `rejects cloud mode`: with `--api-key x`, exit code 1 and stderr matching `/jsonl/`.
  - `exits when another project owns the port`: a second project on the same port exits with code 1, with stderr matching `/--port/`. Repeat with a SQLite-mode server as the owner.
  - `the same project can share the port`: the second process stays running.
  - `tools refuse another project's server`: `handleTool("agentation_get_all_pending", {})` in JSONL mode, pointed at another project's server, rejects with `/different project/`. Pointed at its own project's server, it succeeds.

- [ ] **Step 3: Run `pnpm test` in `mcp/`.** Expected: new tests fail.

- [ ] **Step 4: Implement**

  - `startHttpServer`: in JSONL mode, throw if an API key is given, and call `getStore()` before listening. Both command-line entry points print the message and exit with code 1, with no stack trace.
  - `assertSameStore`: fetch `/health`. If it responds with a different or missing `store`, throw a message that names this project's file and says the server belongs to a different project and to choose another `--port`. If the server cannot be reached, return, so the existing connection errors apply.
  - On `EADDRINUSE` in JSONL mode, run that check and exit with code 1 if it fails.
  - `handleTool` runs the check first in JSONL mode.

- [ ] **Step 5: Run `pnpm test` in `mcp/`.** Expected: all pass.

- [ ] **Step 6: Commit** `feat(mcp): keep JSONL notes in the right project`

---

### Task 4: Prune command

**Files:**
- Modify: `mcp/src/server/jsonl-log.ts`, `mcp/src/server/jsonl.ts`, `mcp/src/cli.ts` (command and help text), `mcp/test/entry.ts`
- Test: `mcp/test/jsonl-prune.test.cjs`

**Interfaces:**
- Consumes: `parseLog`, `replayLog`, `notesFile`.
- Produces:
  ```ts
  pruneLog(text: string, cutoff: number): { text: string; removed: number; kept: number }  // jsonl-log.ts
  pruneFile(file: string, days: number): { removed: number; kept: number }                 // jsonl.ts
  ```

- [ ] **Step 1: Write failing tests**

  - `removes old finished notes`: notes resolved, dismissed and deleted 31 days ago lose all their lines with a 30-day cutoff. Notes finished 29 days ago, and a pending note 400 days old, remain. Counts are `removed: 3`.
  - `age comes from the last change`: a note resolved 40 days ago with a reply 5 days ago remains.
  - `keeps remaining bytes`: with CRLF lines and unusual JSON spacing, the output equals the input with only the pruned lines removed.
  - `removes lines without an add`, and does not count them as notes.
  - `refuses an invalid file`: throws with the line number, and the file is unchanged.
  - `survives a union merge`: with real git and `merge=union`, one branch prunes a resolved note while the other adds a note. After merging, the store loads, the new note is present, and the pruned note is not pending. A second prune removes any leftovers.
  - Command: `prune` defaults to 30 days. `prune --days 0` removes a note resolved just now. `--days -1`, `--days 1.5`, `--days abc` and `--days` with no value exit with code 1 and change nothing. A missing file prints `Nothing to prune` and exits with code 0. `prune` works with no author set.

- [ ] **Step 2: Run `pnpm test` in `mcp/`.** Expected: new tests fail.

- [ ] **Step 3: Implement**

  A note is removed when it is finished and its `lastAt` is at or before the cutoff. `pruneFile` writes a temporary file in the same folder, re-reads the original, starts again if it changed, then renames. It writes nothing when no lines would be removed. The command prints `Removed N notes, kept M. Review and commit <file>.`

- [ ] **Step 4: Run `pnpm test` in `mcp/`.** Expected: all pass.

- [ ] **Step 5: Commit** `feat(mcp): add a prune command for finished notes`

---

### Task 5: Show existing notes on first load

**Files:**
- Modify: `package/src/components/page-toolbar-css/index.tsx` (the `!sessionEstablished` branch of `initSession`)
- Test: `package/src/components/page-toolbar-css/reconnect.test.tsx`

**Interfaces:**
- Consumes: the existing `getSession`, `scopeSession` and `applySessionFeedback`.

- [ ] **Step 1: Write failing tests**, with no `sessionId` prop and a mock server whose new session already holds notes

  - `shows notes already on a new session`: empty `localStorage` and one pending server note give one marker, and the note is in storage.
  - `keeps unsent local notes too`: one unsent local note and one server note are both shown, and the local one is POSTed exactly once.
  - `continues if loading fails`: when the session GET fails, the unsent local note is still POSTed and the toolbar stays connected.

- [ ] **Step 2: Run `pnpm test` in `package/`.** Expected: the first two fail.

- [ ] **Step 3: Implement**

  After `createSession`, fetch the session before uploading anything. On failure, warn and treat it as empty. Set `existingLayoutAnnotations.current` as the join path does. After `Promise.allSettled(syncPromises)`, if any notes were fetched, call `applySessionFeedback([], notes, session.id)`. It must run after the uploads, because it marks every stored note as synced.

- [ ] **Step 4: Run `pnpm test` and `pnpm build` in `package/`.** Expected: all pass.

- [ ] **Step 5: Commit** `fix: show a session's existing notes on first load`

---

### Task 6: Documentation and the full workflow

**Files:**
- Modify: `mcp/README.md`, `package/example/src/app/api/page.tsx` (the `AGENTATION_STORE` row and storage section)
- Test: `mcp/test/jsonl-workflow.test.cjs`

- [ ] **Step 1: Write the workflow test**, using real git, a bare remote, two clones, and one CLI server per clone on different ports

  1. Sam's server has no notes; the project is pushed.
  2. Alex pulls, posts a note to `/pricing` over HTTP from a different port, commits and pushes.
  3. Sam pulls while the server is running. `GET /sessions/:id` returns the note with `authorId: "Alex"`. Sam resolves it through `handleTool("agentation_resolve", …)`, then commits and pushes.
  4. Alex pulls. Alex's running server reports it as `resolved`, and the file's last line has `by: "Sam"`.
  5. Both add notes without pulling. With `merge=union`, the merge succeeds and both servers list both notes.

- [ ] **Step 2: Run `pnpm test` in `mcp/`.** Expected: all pass. Fix the owning task's code if not.

- [ ] **Step 3: Write the docs.** In `mcp/README.md`, add "Sharing notes through git": a project `.mcp.json` example that sets `AGENTATION_STORE` to `jsonl`, author rules, the `.gitattributes` line, the review workflow, `prune`, one port per project, and every item in the spec's Known limits. Update both `AGENTATION_STORE` tables to list `jsonl`.

- [ ] **Step 4: Check it in a browser.** Run two copies of a small app on different ports, using the locally built packages and separate browser profiles. Confirm that a note made in one appears as a pin on the first load of the other after a git pull, and that it disappears after being resolved and pulled back. Save screenshots outside the repo.

- [ ] **Step 5: Run everything:** `pnpm test` in `mcp/` and `package/`, then `pnpm build` in both. Expected: all pass.

- [ ] **Step 6: Commit** `docs: explain sharing notes through git`
