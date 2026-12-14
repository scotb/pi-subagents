# self-compact fork notes

This fork (`scotb/pi-subagents`, branch `self-compact`) adds child self-compaction to
pi-subagents: children get `view_context` / `self_compact` tools, and the runner's
drain-hold gate keeps the parent from settling a child while a compaction is in flight.

## Intentional divergence from upstream

The fork modifies the 7 bundled `agents/*.md` files:
- adds `self_compact, view_context` to each agent's `tools:` allowlist
- adds `subagentOnlyExtensions: /home/ubuntu/.pi/agent/extensions/self-compact`
  (sandbox-specific path — the extension's install location in the pi-sandbox container)

Consequently **4 upstream unit tests fail by design** (verified identical before and
after the 2026-10-20 rebase to v0.79.2):

| Test file | Failing test(s) | Why |
|---|---|---|
| `test/unit/agent-frontmatter.test.ts` | bundled standard agents keep bounded tool allowlists | allowlists now include the two self-compact tools |
| `test/unit/agent-management.test.ts` | reports bundled reviewer supervisor contact without mutation tools in capabilities | same |
| `test/unit/agent-overrides.test.ts` | keeps strict builtin tools unless a role opts into inheritance | same |
| `test/unit/default-extensions.test.ts` | subagent extension defaults (3 subtests) | the `subagentOnlyExtensions` field changes ambient discovery/loading |

These are **not** regressions. Do not "fix" them by reverting the agent changes.

## Known flaky under load

`test/unit/await-async-run.test.ts` → `rejects with the abort reason while waiting`
fails in full-suite runs under CPU contention; passes in isolated runs on both the
rebased and pre-rebase trees.

## Environment-specific failures (not regressions)

`test/unit/run-child-session.test.ts` does not run green in the pi-sandbox
container (verified identical on pre- and post-rebase trees, 2026-10-27):

- `settles a timed-out run whose session creation never returns` (upstream
test) hangs and cancels the rest of the file: the run settles only through
the unref'd 3s abort-backstop timer, and the isolated test process has
nothing else keeping the event loop alive, so node exits first. Verified to
fail identically on pure upstream v0.83.0 (`d9c5ca29`) — an upstream issue.
- `delivers the resumed task as a prompt` and `defers a timeout kill` (fork
tests) fail the same way on the pre-rebase tree (`45327ce1`) as on the
rebased tree: their settle paths also rest on unref'd timers (resume
delivery grace window / abort backstop).
- `re-routes the resumed task to a follow-up` (fork test) passes in isolated
runs.

The `fileLaunch` test helper was missing the `capture` key required by the
current launch API (TypeError in `armFinalDrainTimer`); fixed in `49c81936`.

These are environment artifacts (isolated node:test process + unref'd
timers), not regressions. Do not chase them when rebasing.

`test/unit/extension-module-preload.test.ts` (upstream test, added after the
fork point; the fork does not touch `src/extension/index.ts` or this test)
fails in the pi-sandbox container (node v22.23.3, verified 2026-11-05): under
`t.mock.timers`, the tick fires the 1s preload timer but the async dynamic
`import()` inside the callback cannot resolve within the synchronous tick, so
`executorLoaded()` is still false at the assertion. It also stalls the
full-suite parallel run (all other files complete); in isolation it finishes
in seconds with the single assertion failure. Same category as above:
upstream/environment artifact, not a fork regression. When running the full
suite in this container, expect this one additional failure.

## Rebase log

- 2026-10-20: rebased onto v0.79.2 (`7927cf21`). The 4 known failures were
  verified identical.
- 2026-10-27: rebased onto v0.83.0 (`d9c5ca29`) from fork point `7927cf21`.
  Two conflict stops, both resolved by keeping both sides:
  - `581cb057`: upstream structured-output follow-up block (#2997) + fork
    self-compact settle-skip guard in the prompt-resolution path — both
    kept, upstream block first.
  - `f93d0e11`: state vars, `compaction_start` handler, `compaction_end`
    handler (two separate `if` blocks), and the test file (upstream
    `runFinalReply` tests + fork resume-gate tests) — all kept.
  Follow-up: `49c81936` test-helper fix (`capture` on `fileLaunch`).
  Typecheck passes; the 4 known failures verified identical.
- 2026-11-05: rebased onto pi 1.5.0 (upstream main `0cfc8ff1`) from fork
  point `d9c5ca29`. No conflict stops — all 11 fork commits applied
  cleanly. Follow-up: devDeps bumped (`@earendil-works/pi-*` 1.2.0 →
  1.5.0). Note: the first typecheck after the devDep bump showed ~17
  errors — all caused by stale **nested** `pi-ai`/`pi-agent-core`/`pi-tui`
  0.87.0 copies orphaned in `node_modules/@earendil-works/pi-coding-agent/
  node_modules` by the previous install (class-identity mismatches). Fixed
  with `rm -rf node_modules && npm ci`; typecheck then passed clean
  against pi 1.5.0 with no source changes. The 4 known by-design failures
  (6 subtests) verified identical.
- 2026-11-19: rebased onto v0.88.0 (upstream main `c99503ae`) from fork
  point `0cfc8ff1`. No conflict stops — all 14 fork commits applied
  cleanly. Note: the initial rebase attempt used `d9c5ca29` as the fork
  point, which replayed 66 upstream commits and conflicted immediately in
  `docs/configuration.md` — aborted and redone from the true fork point
  (`git merge-base upstream/main self-compact` = `0cfc8ff1`). Content diff
  of the patch series: SHAs plus one context line in the `ab3c47ca` patch
  (upstream replaced `updateActivityState(now)` with
  `pauseForSupervisorWait(timeoutTimer, evt)` in #3246/#3248) — fork's own
  lines byte-identical. Follow-up: devDeps bumped (`@earendil-works/pi-*`
  1.5.0 → 1.5.2) to match running pi 1.5.2, clean `node_modules` reinstall
  (lockfile regenerated first — `npm ci` refuses a stale lock). Typecheck
  passes; the 4 known by-design failures (6 subtests) verified identical
  against 1.5.2.

## Rebase checklist

1. `git tag backup/self-compact-pre-rebase-<date> HEAD`
2. `git fetch upstream && git rebase --onto upstream/main <fork-point> self-compact`
3. `npm run typecheck`
4. Run the 5 test files above — expect exactly the 4 documented failures
5. Content-diff old vs new patch set (`git diff <fork-point>..HEAD` before/after,
   stripped of index/@@ headers) to confirm the fork commits survived intact
6. Dev mode: restart the container with `--dev`, smoke-test a worker child
   (it should list `self_compact` and `view_context` among its tools)

## Pi 1.6.0 compatibility (2026-11-20)

Not a rebase — no upstream rebase performed (upstream main `6a1ce6d` not
incorporated). Compatibility commit for Pi 1.6.0 (v1.6.0 tag
`faac5858`), prepared and verified against a detached 1.6.0 worktree
before landing on `self-compact`:

1. devDeps `@earendil-works/pi-*` 1.5.2 → 1.6.0.
2. `overrides: {"undici": "$undici"}` → `{"undici": "8.12.4"}`. The
   reference form breaks npm arborist on the 1.6.0 tree ("Unable to
   resolve reference $undici" — the 1.6.0 peer set no longer resolves
   the reference). Verified: 1.6.0 tree installs cleanly with the
   concrete pin.
3. Two type fixes — the 1.6.0 TUI API made `Component.render` return
   `readonly string[]`: `src/extension/index.ts` (slash-result
   container) and `src/tui/render.ts` (`capCompactMainWindowResult`)
   render annotations `string[]` → `readonly string[]`.

Verification (detached worktree, 1.6.0 deps): typecheck PASS. Baseline
files: the 4 known by-design failures identical;
`child-session-queued.test.ts` 2 subtests fail — verified identical on
1.5.2 (pre-existing/environment, not a 1.6.0 regression).

## Rebase onto upstream main 6a1ce6d8 (v0.89.1) — 2026-11-20

Fork point `c99503ae` (v0.88.0). All 18 fork commits applied cleanly —
zero conflict stops. Upstream delta: 33 commits (incl. #3304 process-proof
settlement fix, #3305). Content diff of the patch series: SHAs only —
no fork content lost. Post-rebase head: `410ac704` (1.6.0 compatibility
commit on top). DevDeps remain 1.6.0, `overrides: {"undici": "8.12.4"}`
intact. Typecheck PASS; the 4 known by-design failures verified identical
(agent-frontmatter 28 ok, agent-management/agent-overrides/default-
extensions file-level failures). Backup tag:
`backup/self-compact-pre-rebase-2026-11-20`. Pushes: user runs
`git push --force-with-lease origin self-compact` and
`git push origin main`.
- 2026-11-28: rebased onto upstream main `1613d5ed` from fork point
  `6a1ce6d8` (v0.89.1). 19 commits, 3 conflict stops:
  - `51dafb19` (test/unit/async-execution.test.ts): import list — kept the
    fork side (adds `extendRecoveryResumeBudget`); the removed upstream line
    now contains `executeAsyncSingle` (upstream-added) in the new base.
  - `24524da2` (package.json + package-lock.json): 1.5.0 devDeps bump —
    took the fork side in both (lockfile conflict stripped, fork side kept).
  - `410ac704` (src/extension/index.ts + src/tui/render.ts): readonly
    `string[]` render annotations — kept the fork side.
  Content diff of the patch series: SHAs plus the expected import-line
  context — no fork content lost. Follow-up: devDeps bumped
  `@earendil-works/pi-*` 1.6.0 → 1.7.0, `overrides: {"undici": "8.12.4"}`
  verified intact (clean `npm install` against 1.7.0 — the concrete pin
  still resolves). Typecheck PASS against 1.7.0 with no source changes.
  The 4 known by-design failures verified identical (agent-frontmatter
  95/94, agent-management 70/69, agent-overrides 64/63, default-extensions
  9/6); extension-module-preload 1 env assertion; run-child-session env
  failures (unref'd timers); await-async-run 13/13 isolated. Backup tag:
  `backup/self-compact-pre-rebase-2026-11-28`. Pi main head at build time:
  `356d346e` (9 commits past the v1.7.0 tag). Pushes: user runs
  `git push --force-with-lease origin self-compact` and
  `git push origin main`.
- 2026-12-05: rebased onto upstream main `84735ce7` from fork point
  `1613d5ed`. 21 commits, zero conflict stops. Content diff of the patch
  series: identical (SHAs only — no fork content lost). Follow-up:
  `110f94a6` Pi 1.8.0 compatibility — devDeps `@earendil-works/pi-*`
  1.7.0 → 1.8.0, and an explicit `path.dirname(sessionFile)` sessionDir in
  `SessionManager.open` (child-session.ts): pi 1.8.0 changed
  `open(path, undefined)` to use the session cwd's default directory
  instead of the file's parent directory (new `getCustomSessionDir`,
  changed `usesDefaultSessionDir` semantics); child file storage must
  stay in the fork-managed storage dir, so the parent dir is passed
  explicitly — restores the 1.7.0 behavior. Typecheck PASS against
  1.8.0. The 4 known by-design failures verified identical
  (agent-frontmatter 95/94, agent-management 70/69, agent-overrides
  64/63, default-extensions 9/6); extension-module-preload 1 env
  assertion; run-child-session env failures (unref'd timers, 0/0);
  await-async-run 13/13 isolated. Backup tag:
  `backup/self-compact-pre-rebase-2026-12-04`. Pi main head at build
  time: `0c09d43a`. Pushes: user runs
  `git push --force-with-lease origin self-compact` and
  `git push origin main`.
- 2026-12-06: rebased onto upstream main `5781b594` from fork point
  `84735ce7`. 23 commits, 1 conflict stop:
  - `390f222e` (src/runs/background/run-child-session.ts +
    test/unit/run-child-session.test.ts): the fork's resume-delivery gate
    supersedes upstream's plain `if (interrupted || timedOut || stopped)`
    prompt block — kept the fork's gate (`armResumeDeliveryGate`,
    `deliveryMode`, follow-up path). Test file kept both sides:
    upstream's #3406 partial-result test plus the fork's three
    resume-delivery-gate tests.
  Content diff of the patch series: SHAs plus base-context shifts around
  the conflict — no fork content lost. Follow-up: Pi 1.10.0
  compatibility — devDeps `@earendil-works/pi-*` 1.8.0 → 1.10.0, and the
  built-in MCP readiness probe in child-session.ts rewritten: Pi 1.10 no
  longer honors codemode `reachesTools` (it always returns `[]`), so the
  synthetic codemode `tool_call` probe can no longer gate MCP startup. The
  probe now awaits each connecting server's pending namespace
  (`pi.getPendingNamespaces()`): `ready` settles when the server's tools
  are registered and rejects with the connection-failure reason. Typecheck
  PASS against 1.10.0. The 4 known by-design failures verified identical
  (agent-frontmatter 95/94, agent-management 72/71, agent-overrides 64/63,
  default-extensions 9/6 — agent-management +2 tests from upstream).
  Backup tag: `backup/self-compact-pre-rebase-2026-12-06`. Pi main head at
  build time: `2950b742` (40 commits past the v1.10.0 tag — p4 app work,
  not coding-agent CLI). Pushes: user runs
  `git push --force-with-lease origin self-compact` and
  `git push origin main`.
