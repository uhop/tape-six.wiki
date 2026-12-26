# The current version: 1.x

- 1.19.0 _**Some runs that passed before now fail, each for a problem that 1.18.1 hid.** A test that
  runs past its `timeout` fails with `Timed out after <n>ms`, and the run goes on without waiting
  for it; it used to pass with a `TIMED OUT` comment. A test file that doesn't exist, named on the
  command line or in the configuration, fails the run before its first test; it used to be skipped.
  `tape6-proc` fails a file with no tests, as `tape6` and `tape6-seq` do. A file that can't load
  fails at once in the browser runners and the web application. **Changed defaults.** Every runner
  gives a file 30 s to start its first test and fails it at that limit: `TAPE6_WORKER_START_TIMEOUT`
  was 5 s, and only `tape6` and `tape6-seq` used it. A file that loads and registers no test still
  fails after 5 s. `TAPE6_WORKER_TIMEOUT` counts from the file's first report, so loading no longer
  uses it up. **File patterns need Node 22, Bun 1.2.2, or Deno 2.4.** The runtime's own `glob`
  replaces tape-six's matcher, so a pattern can also use `?`, `[ab]`, and `{a,b}`, and `**` no
  longer enters `node_modules` or a folder that starts with a dot. Files named in full still work on
  older versions of Bun and Deno. Node before 22.17, and Node 24.0, print a warning that `glob` is
  experimental. See [Lists of files](./Set-up-tests#lists-of-files). **New: named test groups.** Any
  other list in the `tape6` section is a group: `npx tape6 '@dom' tests/test-a.js` runs the group
  `dom` and one more file, and `'!@dom'` runs the configured tests without the group. A folder in a
  list on the command line stands for the configured tests in it. **New: a filter by test name.**
  `npx tape6 --filter 'last line'` runs the top-level tests whose names contain the text, and
  `TAPE6_FILTER` does the same for a file that you run directly. The report says how many tests
  matched, and a run with no match fails. **Bug fixes: a run ends, and reports everything.** A file
  stuck before its first test no longer holds up `tape6-seq`, `tape6-proc`, or a browser run.
  `tape6-proc` sends `SIGKILL` to a stuck file that ignores `SIGTERM`. A browser run ends when a
  page or the runner itself breaks, and a failed run in Firefox no longer hangs under `--flags FO`.
  An assert in a callback after a fail-once stop no longer crashes its worker. **Bug fix: an error
  in a hook costs only its own tests.** The report names the hook, and the rest of the run goes on;
  the file's remaining tests used to be lost. See
  [When a hook throws](./Before-and-after-hooks#when-a-hook-throws). **Bug fix: a test that the run
  stops is not a failure.** When one file failed under fail-once, a test in another file that passes
  `t.signal` on was reported as failed too, with an `AbortError`. **Bug fix: a test's fakes no
  longer reach tape-six's own timers.** A test that fakes `setTimeout` or `requestIdleCallback`
  keeps its `timeout`, and can't hang the run; on Deno, `mock.timers` still stops them.
  **Improvements.** An assert that a test makes after its end is labeled
  `LATE (from "<test name>")`. A run in which no file matches names the patterns it tried. A direct
  run under the TAP reporter honors fail-once, and `tape6-seq` stops a test at its next assert.
  `--start-server` always starts a server for its own run, on a free port when the usual one is
  taken. **Compatibility:** the separate `tape-six-proc` 1.3.1 still runs against this release, but
  when a named file doesn't exist it prints the error, runs nothing, and exits 0. Use tape-six's own
  `tape6-proc` instead. **Docs:** how to
  [record what a page sends](./Utility-‐-tape6‐server#recording-requests), when to use a fake, which
  matchers fit a thrown value, and how Node's compile cache shortens a large suite; the
  `write-tests` skill says what makes a test worth keeping. **Internal:** `resolvePatterns()` takes
  a runtime's name and throws a `FileListError`, `src/utils/find-files.js` replaces `listing.js`,
  `EventServer` holds the start limit (`startTimeout`) and the report of a file that didn't load,
  one module holds the body of every worker, and the design documents left the repository._
- 1.18.1 _**Bug fix: `TAPE6_WORKER_TIMEOUT` fails the file that reaches it, once, and only that
  file.** A worker that stopped on its own at its deadline (its test honored `t.signal`, or the
  deadline landed before the test started) reported no failure, so the run exited 1 while its report
  read `# ok`; only a worker that had to be killed was reported. Every runner now fails a file that
  reaches its deadline with `Terminated after <n>ms`, whichever way its worker stops, and a file
  killed before it reported anything is named on the failure. `tape6-proc` reports a deadline the
  same way, in place of `process has failed, timed out`. The deadline also no longer stops the rest
  of the run: without fail-once (`O`), the files queued behind a timed-out file still run, and with
  it, the deadline stops the run like any other failure. **Bug fix: fail-once stops a `tape6-seq`
  run under the TAP reporter.** The TAP reporter was built without the fail-once flag, so a
  sequential run went on to the next file after a failure. **Bug fix: `tape6-proc` no longer waits
  out the grace period after a crash.** Under fail-once, a run in which a file crashed or failed to
  load waited the whole `TAPE6_GRACE_TIMEOUT` (5 s by default) before it exited. **Bug fix: a killed
  worker no longer swallows the summary.** A message a force-killed worker had queued could reopen
  its file after the kill, nest the next file inside it, and leave the run without its final
  summary. **Documentation:** `tape6-seq` runs all files inside the runner's process, so its
  deadline stops a file only when the test honors `t.signal`; use `tape6` or `tape6-proc` to stop a
  hung test. **Compatibility:** the deprecated `tape-six-proc` 1.3.1 still runs against this
  release, but reports a deadline twice, as its own `process has failed, timed out` and as
  `Terminated after <n>ms`; tape-six's `tape6-proc` reports it once. **Internal:** the deadline
  failure has one home in `EventServer`, and the exit-code conformance tests gained deadline and
  per-reporter fail-once cases, run concurrently._
- 1.18.0 _**`tape6-proc` ships with tape-six.** The runner that runs each test file in its own
  subprocess moved here from the separate `tape-six-proc` package, under the same command name and
  with the same options and configuration as `tape6`; `tape6-runner` accepts `proc` too. Remove
  `tape-six-proc` from your dependencies in the same change that updates `tape-six`. While both are
  installed, the two `tape6-proc` commands collide without a warning (npm, pnpm, and Bun run
  tape-six's, yarn 1 keeps tape-six-proc's), and either one works. Under Bun and Deno, run it
  through `--self` like the other runners: `` bun run `tape6-proc --self` `` or
  ``deno run -A `tape6-proc --self` -r -A``, where `-r` passes an argument to each child, since Deno
  children don't inherit the parent's permissions. Children are spawned with `node:child_process` on
  all three runtimes, so the runner adds no dependencies. **Bug fixes over `tape-six-proc` 1.3.1: a
  subprocess run no longer passes when it failed.** A file that crashed while queued behind a
  failing file skipped its summary, and the run exited 0; a child that exited 0 at its
  `TAPE6_WORKER_TIMEOUT` deadline, or with a test still open, read as a pass; a bail-out did not
  fail the run's exit status. A file whose child exits before its report ends now fails with the
  reason: `exit code: N`, `signal: X`, `timed out`, or `exited mid-test`; a file with no tests still
  passes. A child whose test outlives the drain after a stop exits non-zero when its watchdog forces
  it out, which also fixes that case for `tape-six-proc` 1.3.1, which keeps working against this
  release. **Internal:** CI runs the whole suite under `tape6-proc` on Node, Bun, and Deno, on
  Linux, macOS, and Windows, and the subprocess runner joined the exit-code conformance tests._
- 1.17.0 _**`throws`, `rejects`, and `resolves` return what they caught.** `t.throws()` returns the
  thrown value, `t.rejects()` resolves to the rejection reason, and `t.resolves()` resolves to the
  resolved value, each `undefined` when its assertion failed, so further checks follow as ordinary
  assertions with their own reports: `const e = await t.rejects(p); t.equal(e?.code, 'ENOENT');`.
  The types are `unknown`, `Promise<unknown>`, and a generic `resolves<T>` returning
  `Promise<T | undefined>`; the `doesNotResolve` and `doesNotReject` aliases follow. **Object
  patterns use deep6's `match()` again.** 1.16.0 had moved `t.match`, `t.doesNotMatch`, and the
  object matchers of `throws`, `rejects`, and `resolves` to an open-mode `unify()` that skipped any
  key the actual value lacked, so `t.match({}, {code: 'x'})` passed. They are back on `match()`,
  where every key a pattern names must be present. With the vendored deep6 1.4.0 a plain-object
  pattern does not match a class instance (an `Error`, a `Response`, an instance of your own class):
  match an error by its class, a RegExp, or a predicate, check its fields through the new return
  values, and use deep6's `matchInstanceOf` for a class inside a pattern. Tests written against 1.16
  that match an `Error` with a pattern like `{code: …}` now fail and need one of those forms.
  **Overlapping calls share one run.** A second `close()` on `startServer` or `createTestServer`
  waits for the server to close instead of returning early; `beforeAll` and `afterAll` hooks run
  once when their runs overlap; the browser driver's `cleanup()` closes the browser once; settings,
  timer, and TLS-probe initialization run once for overlapping callers. **`--help` lists the web
  application's flags apart.** `S`, `L`, and `J` act only in the web application; on the command
  line the reporter is chosen by `TAPE6_JSONL`, `TAPE6_MIN`, or `TAPE6_TAP`. **Docs:** `t.equal` is
  `===` except that `NaN` equals `NaN`; `t.skipTest` stands in for one assertion; any value can be
  thrown or rejected, and the matcher sees it as is; the `asPromise` callback is synchronous;
  `record()` is documented in the shipped `write-tests` skill; `tape-six-fast-check` is named where
  property tests come up; each test's JSONL `end` event carries `diffTime`, the source for per-test
  timing; a JS browser test runs in a `srcdoc` frame, where the History API throws. **Internal:**
  `SECURITY.md` and a contribution policy; a `pr.yml` workflow for pull requests, one CI step per
  command, and `ts-test` scripts that quote their globs for Windows; failing-direction tests for
  every assertion; unused `catch` bindings dropped; dev dependencies updated._
- 1.16.4 _**Bug fix: failure diagnostics work outside V8.** `getStackList` matched only V8's
  `    at …` frames, so on Firefox (SpiderMonkey) and Safari/Epiphany (JavaScriptCore) — whose
  frames are `name@url:line:col`, with no `at`, no indent and no message line — it parsed
  **nothing**. Every failure on those engines silently lost its `at:` location, its `stack:` block
  and its cause stack, and the TAP output carried a bare `causeStack:` header with no frames under
  it. Both formats are now parsed, including anonymous `@url:line:col` and `[native code]` frames,
  and the header is omitted rather than left dangling when a stack cannot be parsed at all. Reported
  by Eugene from Epiphany and reproduced in Firefox; measured before and after with all three
  engines (Firefox went from 0 parsed frames to 4, and the cause-chain suite from failing to 18/18).
  The blind spot is worth naming: **the CLI runtime matrix is not an engine matrix** — Node and Deno
  are V8, and Bun runs JavaScriptCore but mimics V8's `Error.stack` and `Error.captureStackTrace`
  for Node compatibility, so `test` / `test:bun` / `test:deno` all exercise one implementation, and
  the browser suite had only ever been run on headless Chrome. `tests/test-stack-parsing.js` now
  carries real captured stacks per host and is the only gate covering the non-V8 branch. **Bug fix:
  `t.bailOut()` fails the run.** A bail-out aborts without failing an assertion, so every verdict
  computed from the failure count read it as a success: `# ok` and exit `0` under the runners, a
  green summary on a directly-run file, and — in the browser — a green test entry, a neutral donut
  and a score card reading "All good!". The verdict now travels on its own channel
  (`State.bailedOut`) instead of being inferred from a count, so the counts stay truthful
  (`failed: 0` is correct — nothing failed) while the run reads as failed everywhere: `# not ok`
  plus a `# bailed out` line in TAP, `⛔` in the terminal, red entries and score card in the web
  app, exit 1 from every entry point. **The browser dashboard shows progress.** It previously read
  "All good! 100% passed" from the first passing assertion onward, before the suite had finished. A
  run in flight is now its own state — amber with "Running tests… N passed" while nothing has
  failed, turning red the moment something does (a mid-run green is a claim about tests that have
  not run yet; a mid-run red is already true), and settling to the usual green or red at the end.
  Counts replace the percentage while running, and a subtle spinner sits in the donut's hole
  alongside the existing corner one. **Internal:** the runtime-vs-engine caveat is recorded in
  `AGENTS.md`; reporters no longer emit an empty `causeStack:`._
- 1.16.3 _**Bug fix: fail-once no longer exits 0 when a worker has to be force-killed.** Under the
  parallel runner with fail-once (`--flags FO` — the documented default), a run whose failing file
  was small and early while a sibling was long-lived could end **silently green**: exit code `0`,
  not one line of output, no summary. The abort machinery was right; the accounting after it was
  not. When fail-once aborts the siblings, a worker that ignores the terminate is force-killed once
  `TAPE6_GRACE_TIMEOUT` expires — and that path tore the worker down without ever closing its task,
  so the runner's task count never reached zero, its completion hook never fired, and with every
  worker now dead the process drained its event loop and took the *default* exit code `0`. The
  failing worker was not the pass-through, so its events were still sitting in a retained lane,
  which the completion path then discarded outright. A force-kill now finalizes the task on the
  parent side: it closes the task itself, and reports a `terminated` event so the scopes the worker
  left open are unwound — without which the report tree stays unbalanced and swallows the final
  summary. Buffered events are flushed at completion instead of dropped, and file scheduling now
  keys off the runner's own stop trigger rather than the reporter's view of it, so a stop raised
  inside a retained lane cancels the queue immediately instead of when that lane happens to flush.
  Node, Bun, and Deno were affected identically; `--par 1` and runs without the `O` flag never were,
  which is why it survived two releases — including tape-six's own `--flags FO` CI, where a green
  run was not proof. Regression-tested end-to-end against the parallel runner
  (`tests/cli/test-force-kill-exit-code.js`) plus unit coverage of the control plane. **Bug fix: a
  worker-deadline kill is reported as a failure.** `TAPE6_WORKER_TIMEOUT` stopped a hung worker but
  recorded nothing, so — unlike fail-once, which always has a real failure elsewhere to carry the
  verdict — a file that hung until its deadline could pass silently. The kill now reports
  `Terminated after <n>ms`. The browser-driver kit (`src/driver/`, the base of `tape-six-puppeteer`
  and `tape-six-playwright`) carried both defects and is fixed alongside, alongside a third: a
  context that refused to close fired no page `close` event and hung the run forever. **Internal:**
  a belt-and-braces exit guard in all six run sites — a run whose stop was requested can no longer
  report green, since a stop is only ever raised by a failure or a bail-out; `EventServer.close()`
  is idempotent, and a task the transport closes during creation is no longer re-tracked as live;
  the invariant is written up in
  [`dev-docs/worker-control-channel.md`](https://github.com/uhop/tape-six/blob/27f25073c4c7e671ca3b4851624d4ea1c3f2a289/dev-docs/worker-control-channel.md)
  § "What the kill owes the run", since the design note had specified drain → grace → kill but never
  what the parent owes the run afterwards, which is exactly where the bug lived; `@types/node`
  bumped to `^26.2.0`._
- 1.16.2 _**Bug fix: fail-once no longer leaks its stop sentinel into `asPromise` tests.** Under the
  parallel runner with fail-once (`--flags FO`), a failing assert inside an `asPromise` async
  callback threw the internal `StopTest` sentinel out of the callback as an unhandled rejection: the
  worker died, the sentinel was recorded as a phantom second failure (`operator: error` with the
  serialized sentinel on Node, an opaque `[object ErrorEvent]` on Bun and Deno), tallies inflated,
  the final summary line vanished, and Deno sprayed worker-channel noise. (1.15.0 swallowed the same
  scenario silently with exit 0; 1.16.0's counting fix turned it noisy-but-honest; this release
  completes the arc.) The `asPromise` wrapper now forwards an async callback's rejection into the
  test's own promise, so the sentinel unwinds through the runner's normal stop path — one real
  failure, correct summary, clean exit, quiet worker channel on Node, Bun, and Deno alike. Side
  benefit: a plain `throw` in an async callback before `resolve()` now reports as an unexpected
  exception instead of hanging the test. Regression-tested end-to-end against the parallel runner
  (`tests/cli/test-fail-once-as-promise.js`). **Bug fix: the web application handles fail-once.**
  The in-browser runner (`tape6-server`'s web app) hung on every fail-once run: an unguarded
  reporter in its report chain let the sentinel escape and break the completion sequence (now
  guarded like its siblings), and its test iframes received a stale flag string (`'F'` instead of
  the run's actual flags), so fail-once never armed in-page. The web app now passes the run's full
  flags through; its dashboard totals match the CLI runner's for the same suite. **Internal:** the
  web app adopted the shared `driver/bootstrap` module (shipped in 1.15.0), retiring the last
  hand-rolled copy of the in-page bootstrap; the browser `defer` now bounds `requestIdleCallback`
  starvation (`{timeout: 50}` — hidden or headless iframes may never go idle, which could stall
  next-file scheduling); the error-chain tests split into browser-safe and CLI-only halves so their
  browser coverage returned; the `EventServer` queue tests await the deferred start instead of
  racing a fixed sleep against `requestIdleCallback`; tape-six's own browser suite is 100% green
  again (284 asserts, verified headless)._
- 1.16.1 _**Failure diagnostics unchain `Error.cause` and `AggregateError`.** Serialized events now
  carry `cause` chains and `AggregateError` `errors` members (cycle-safe — a cyclic cause chain
  becomes a `Circular` marker), and both reporters render them with failures: `causes:` labels the
  chain outermost-to-root, `causeStack:` shows the deepest cause's stack frames, and `errors:` lists
  aggregate members collected from every link — all YAMLish-safe in TAP output. Wrapped root causes
  stay visible: a fast-check counterexample now shows the predicate's own failing line, and a Node
  `fetch failed` shows the `ECONNREFUSED` underneath. The chain walker `getErrorChain` ships in
  `tape-six/State.js` (typed) for the sister reporters. **Docs:** the wiki property-based-testing
  page gained race-condition (`fc.scheduler`) and model-based testing sections with examples
  verified against fast-check 4.9, and documents the cause-chain payoff for property failures.
  **Internal:** a fast-check failure-shape recognition (named `property` failures parsed from fc's
  message text) was implemented and deliberately reverted — free-text parsing is brittle and
  per-library event fields would break the uniform event protocol; the generic cause-unchaining
  delivers the same visibility structurally. The vendored deep6 1.4.0 now carries upstream
  `@ts-self-types` directives, closing that half of the release-digest sidecar findings._
- 1.16.0 _**Bug fix: parallel fail-once no longer masks failures.** The default parallel runner
  (`tape6`) with fail-once (`--flags FO` — the documented default) could intermittently report green
  — `failed: 0`, exit 0 — on a suite containing a real failure, with likelihood growing with suite
  size (near-certain at a few hundred tests). The cause was an event-ordering race in the
  aggregating reporter, not the abort machinery: fail-once aborts sibling workers the moment the
  failing event arrives (keyed off the raw event, by design), but that event is often still buffered
  behind the pass-through worker's output; a terminated sibling's stop-marked event, delivered
  first, marked the hub reporter's state chain `skip`, so the failure — when its buffer finally
  flushed — was re-stamped as skipped and never counted. `State.preprocess` now stamps every event
  it touches (`processed: true`) and counts pre-stamped worker events by their own flags: the hub
  chain is never skip-poisoned by forwarded events (it still arms `stopTest`, which stops file
  scheduling), so a buffered failure counts as failed regardless of delivery order. `tape6-seq`
  semantics are unchanged, and aborted parallel runs no longer inflate `skipped` — their totals now
  match the sequential runner's. Covered by a deterministic regression test
  (`tests/test-event-aggregation.js`) that replays the exact delivery order; the counting rule is
  documented in `ARCHITECTURE.md` and
  [`dev-docs/worker-control-channel.md`](https://github.com/uhop/tape-six/blob/27f25073c4c7e671ca3b4851624d4ea1c3f2a289/dev-docs/worker-control-channel.md).
  **Vendored `deep6` 1.4.0 — assertions compare by value.** The vendored `deep6` moved from 1.2.0 to
  1.4.0 (headline changes: shared-reference equality fixed, `circular` is now a semantics enum,
  `EnvMap` default). tape-six pins its comparison semantics explicitly: `t.deepEqual` and friends
  pass `circular: true` — the cheapest value-preserving mode (bisimulation) — making value equality
  the stated contract (`'graph'`, strict pointer-structure comparison, is deliberately not used).
  Object-pattern matchers (`t.throws`/`t.rejects`/`t.resolves` patterns, `t.match`/`t.doesNotMatch`)
  now use open-mode `unify()` directly instead of `match()`: plain patterns match class instances by
  their own properties — an `Error`'s `code`, its own non-enumerable `message`, and nested `cause`
  chains all work — while a pattern key the target does not own constrains nothing, prototype
  getters are not read, and registered types (`Date`, `RegExp`, typed arrays, `URL`) never match
  plain patterns. Semantics documented in `TESTING.md` and the AI docs; matcher tests extended to
  pin them. **Internal:** the code-transformation moonshot design note moved out of the repo to
  continue as its own project; retired `.windsurf` skill copies removed; `prettier` refreshed to
  `^3.9.6`._
- 1.15.0 _**Request recorder.** `record(handler?)` joins the HTTP test harness
  (`tape-six/server.js`): it wraps (or replaces) a request listener and eagerly buffers every
  request it serves as a plain `{method, url, headers, body}` object onto its `requests` array —
  assert with `t.match` + `t.any`, reset with `requests.length = 0`; without a handler it answers
  204, with one it delegates after the body is drained (the delegate reads `entry.body`, its third
  argument). The harness also gained its first wiki page: [tape-six/server](server).
  **Browser-driver kit.** New `src/driver/` subsystem hosting everything the Puppeteer/Playwright
  companion packages used to hand-mirror (~650 near-identical lines each): `bootstrap.js` (the
  in-page harness text — srcdoc/importmap injection, `__tape6_*` wiring), `TestWorker.js` (the
  shared per-task BrowserContext+Page lifecycle on top of `EventServer`, cooperative drain +
  grace-timeout force-kill), and `cli.js` (`runDriverCli` — the whole driver-bin flow, including
  `--start-server` self-launch). A driver package now supplies only a four-member adapter
  (`supportedBrowsers`, `launchBrowser`, `newContext`, `pageErrorEvent`) and a one-call bin;
  `tape-six-puppeteer` and `tape-six-playwright` adopt it at their next releases. Design note:
  [`dev-docs/browser-driver-kit.md`](https://github.com/uhop/tape-six/blob/27f25073c4c7e671ca3b4851624d4ea1c3f2a289/dev-docs/browser-driver-kit.md).
  **Bug fix: failing `todo` assertions no longer crash the run.** A failing assert inside
  `test.todo()` hit a missing stack trace and threw inside the reporter — killing the process
  mid-run under the default reporter and truncating TAP output. Stacks are now collected for all
  displayed failures and both reporters tolerate their absence. **TAP conformance.** The TAP stream
  was audited against `tap-parser` (strict) and Perl's `prove`/TAP::Harness across both output
  variants and all event shapes, and fixed: test-point ids are now sequential `1..N` (nested tests
  and multi-file runs previously emitted duplicates — the TAP reporter renumbers by default),
  monochrome (`NO_COLOR`) output is no longer corrupted by internal style names, YAML diagnostics
  quote hostile strings/keys/dates correctly, an internal marker key no longer leaks into
  `expected`/`actual`, and stack frames are emitted as a quoted YAML list so Perl's YAMLish parser
  reads them (it has no block scalars). **Typings.** `EventServerReporter.state` declares `failed`;
  `Tape6Config` declares the core-owned `server` section (`Tape6ServerConfig`); `TestEvent` declares
  its protocol spine (`type`, `test`). **Internal:** cross-runtime conformance, recorder, and
  fake-driver test suites; a real-Playwright end-to-end validation of the kit; the
  console-interception demo moved to `tests/manual/` so `npm test` output is fully silent (a
  spawn-based capture test keeps the coverage); `ARCHITECTURE.md`/`AGENTS.md` layout updates._
- 1.14.1 _**Bare-run keep-alive.** A test file executed directly (`node tests/test-foo.js` — no
  runner) could exit with code 0 mid-suite, silently truncating output: when a test awaited only
  unref'd timers (`AbortSignal.timeout()` is unref'd on Node and Bun), the event loop drained and
  the process exited before the test queue was done. `testRunner` now holds a ref'd keep-alive
  interval from entry to completion, so bare runs always finish; runner-managed runs were never
  affected (their IPC channels already pin the event loop). Covered by a cross-runtime spawn
  regression test. **Sidecar typings fixes.** `EventServerReporter.state` dropped its index
  signature — class types have no implicit index signature, so class-typed states (like `State`)
  were unassignable under checked JS. The pass-through option bags in the `.d.ts` sidecars
  (`EventServerOptions`, `Tape6Config`, `RunnerFlags`, parsed CLI flags) switched their index
  signatures from `unknown` to `any`, so driver siblings and checked-JS consumers read pass-through
  keys without casts — the keys belong to the runners that pass them, not to the base contract. New
  type-assignability tests cover both. **Internal:** two research notes added under `dev-docs/`
  (testing landscape & directions, code-transformation moonshot); dev dependencies refreshed —
  `typescript` 6.0 → 7.0, with the suite and `ts-check` clean under the native TS 7 compiler._
- 1.14.0 _**Shared control-plane client.** `src/utils/controlFetch.js` is hoisted from the browser
  providers into core, importable as `tape-six/utils/controlFetch.js` (with a `.d.ts` sidecar).
  `createControlFetch(rootFolder?)` builds the client the driver siblings use to call the test
  server's control endpoints (`/--tests`, `/--patterns`, `/--importmap`): every request carries a 3s
  hard deadline (a dying listener can accept and never answer); `https:` requests walk a TLS trust
  ladder scoped to control requests only — `TAPE6_CERT` pinned as CA, else the cached self-signed
  cert under `node_modules/.cache/tape6/cert.pem`, else relaxed verification; timeouts surface as
  `code: 'ETIMEDOUT'` and are never retried on a lower rung. `isProtocolMismatch(error)` names the
  TLS-against-plaintext case (an h1 server behind an `https:` URL). The endpoints and the cert-cache
  location are core's contract — `tape-six-puppeteer` and `tape-six-playwright` previously
  hand-mirrored this module byte-for-byte and will import it from core at their next release. **Type
  declarations for more modules.** New `.d.ts` sidecars (adjacency + `// @ts-self-types`, like
  `EventServer.js` before them) for `State.js`, `test.js`, `utils/config.js`,
  `utils/makeDeferred.js`, and `utils/timer.js` — the full sister-imported surface is now typed, so
  driver siblings type-check against real declarations instead of `any`. **Deno realpath shim
  removed.** Deno 2.9.1 shipped the fix for
  [denoland/deno#35551](https://github.com/denoland/deno/issues/35551)
  (`fix(npm): realpath npm bin main module`), so the 1.11.0 workaround is retired:
  `bin/tape6-deno-main.js` is folded back into `bin/tape6-deno.js` with its original static imports.
  Deno 2.8.x and ≥ 2.9.1 work; only the buggy 2.9.0 needs an upgrade. **Internal:**
  fleet-conventions delta pass (retired AI-rules mirror files removed,
  `.github/copilot-instructions.md` lowercased, `llms`/`llmsFull` package fields dropped, HTTPS
  clone instructions in `CONTRIBUTING.md`); the wiki gained a curated `_Sidebar.md`, a
  `# Documentation` hub on `Home`, and a wiki-search index._
- 1.13.0 _**`EventServer` type declarations.** New `.d.ts` sidecar for
  `tape-six/utils/EventServer.js` (resolved by adjacency plus the `// @ts-self-types` directive,
  like `server.js` / `response.js` / `test-server.js` before it). It types the constructor
  `(reporter, numberOfTasks?, options?)`, the DATA-plane machinery (`report` / `close` /
  `createTask` / `execute`), and the CONTROL-plane transport hooks `makeTask` / `destroyTask` with
  the `DestroyReason` contract (`done | failOnce | timeout`, per
  [`dev-docs/worker-control-channel.md`](https://github.com/uhop/tape-six/blob/27f25073c4c7e671ca3b4851624d4ea1c3f2a289/dev-docs/worker-control-channel.md));
  plus the structural `EventServerReporter` interface (any tape-six reporter qualifies),
  `EventServerOptions` (`graceTimeout` / `workerTimeout` and runner-specific passthrough keys), and
  the runner-assigned `done` completion hook. Task ids are typed as strings, matching every runner.
  This lets the driver siblings (`tape-six-proc`, `tape-six-puppeteer`, `tape-six-playwright`) drop
  their `/** @type {*} */` casts on `extends EventServer` and adopt `.d.ts` sidecars themselves.
  **Internal:** an explicit least-privilege `permissions` block on the manual Windows CI workflow; a
  comment-convention cleanup pass._
- 1.12.0 _**Pluggable test server (`tape6-server` v2).** The browser-test server now hosts fixture
  plugins for real-wire testing (chunked streaming with controlled timing, SSE, stateful ETag
  resources, upload sinks). A plugin claims a URL prefix and handles requests with a WHATWG
  `fetch(request) → Response | (async) iterable | undefined` contract behind a small adapter that
  owns streamed bodies (`duplex: 'half'` request streams, unbuffered response streaming) and wires
  client disconnects to `request.signal`; a bare (async) generator function is enough for a trivial
  data fixture (`Uint8Array` chunks pass through, strings are UTF-8, other values become JSONL
  lines; the content type is inferred from the first chunk). Routing: reserved control endpoints
  (`/--tests`, `/--patterns`, `/--importmap`, new `/--plugins`) → plugins by longest prefix →
  statics — the GET/HEAD method gate moved into statics, so plugins see all verbs. Registration is
  **static** (`tape6.server.plugins` config + repeatable `--plugin`) and **dynamic**
  (`GET`/`PUT`/`DELETE /--plugins`: one namespace, `PUT` replaces by name after closing the old
  instance and re-imports the module — pleasant for watch-mode iteration; wire-mounted specifiers
  are contained to the server root; `--no-remote-plugins` disables mutations). A tiny reference
  plugin ships in-tree and mounts `/--echo`. **Embeddable core.** New `tape-six/test-server.js`
  exports `createTestServer()` and the scoped `withTestServer()`; the default `port: 0` gives
  parallel test files collision-free servers by construction, and inline plugins (factories,
  records, generator functions) are accepted. `bin/tape6-server.js` is now a thin CLI shell over it.
  **HTTP/2 mode.** `--h2` / `TAPE6_PROTOCOL=h2` / `tape6.server.protocol` serves HTTPS with ALPN
  h2 + HTTP/1.1 on one port via the `node:http2` compat API — plugins are untouched; HTTP/1.1
  cleartext stays the default (self-signed TLS taxes manual debugging and service workers).
  Node-only server mode. Certificates: `TAPE6_CERT`/`TAPE6_KEY` (mkcert route) or an auto-generated
  openssl self-signed cert cached under `node_modules/.cache/tape6/` and reused until expiry/host
  mismatch. Chief motivation: browser `fetch()` upload streaming is Chromium + h2/h3-only.
  **Platform note:** Bun doesn't emit `'close'` on the server response when a client disconnects —
  the adapter also watches the request/socket, so abort propagation works on Node, Bun, and Deno
  alike. **Bugfix:** the per-test `timeout` option no longer keeps the process alive after the suite
  finishes — the timeout race left its losing `setTimeout` uncleared, so sequential (`tape6-seq`)
  and direct runs lingered until the largest pending per-test timeout expired (up to 30 s once the
  new test-server tests started using the option); the timer is now cleared when a test completes in
  time, and the uncancellable `src/utils/timeout.js` helper was removed. **Docs:** new
  [`dev-docs/pluggable-test-server.md`](https://github.com/uhop/tape-six/blob/27f25073c4c7e671ca3b4851624d4ea1c3f2a289/dev-docs/pluggable-test-server.md)
  design note; the wiki `tape6-server` page rewritten (plugins, embedding, HTTP/2); `TESTING.md` +
  AI docs updated. **Internal:** fleet-conventions compliance pass — internal default-export modules
  gained named export mirrors (`TestWorker` ×4, `EventServer`, `defer`, `yamlFormatter`, `timeout`,
  `echo`), legacy per-project `.claude/commands` / `.windsurf/workflows` copies removed in favor of
  the global skills; `prettier` pinned as a devDependency (`^3.9.4`); `@types/node` bumped to
  `^26.1.0`._
- 1.11.0 _**Invariant host hooks.** Three small additions let an external library route assertions
  into a running tape6 test. `index.js` installs an invariant host at
  `globalThis[Symbol.for('tape6.invariant.host.v1')]` (`{version, report(assertion)}`) **at module
  load** (not `init()`, so a consumer's `hasHost` snapshot is reliable). `getTester()` returns the
  innermost running `Tester` (top of the active test stack), or `null` outside a test.
  `Tester.reportAssertion({ok, message?, marker?, operator?, expected?, actual?})` reports an
  assertion with an externally captured `marker` so the reported source location points at the
  caller, not the adapter; with no `operator`/`expected`/`actual` it behaves like `assert`/`ok`.
  These are the coordination point for the new **zero-dependency `tape-six-invariant` companion
  package**, whose `check()` calls materialize as real assertions on the current test under a tape6
  run and are inert/configurable otherwise — they are integration primitives, not user-facing
  assertions. Full design:
  [`dev-docs/sister-assert-library.md`](https://github.com/uhop/tape-six/blob/27f25073c4c7e671ca3b4851624d4ea1c3f2a289/dev-docs/sister-assert-library.md).
  **Deno 2.9.0 workaround.** Deno 2.9.0 stopped realpath-ing a symlinked `node_modules/.bin` entry
  **when a `package.json` is present** (node-compat mode), so `tape6-deno`'s relative `../src/…`
  imports resolved one directory wrong and `test:deno` broke (Deno 2.8.x and Node/Bun are
  unaffected). `bin/tape6-deno.js` is now a thin realpath shim that loads the actual runner
  `bin/tape6-deno-main.js` (original clean static imports, untouched) — chosen over inlining dynamic
  imports into the runner so the working code stays pristine. Restores the Deno runner on 2.9.0
  while staying correct on 2.8.x; confirmed a clean regression with faithful and minimal repros and
  filed [denoland/deno#35551](https://github.com/denoland/deno/issues/35551). **Internal:**
  fleet-conventions conformance pass (AI-docs sync for the new exports, a ~90-comment
  narrating-comment sweep, `.gitmodules` SSH→HTTPS); `@types/node` bumped to `^26.0.1`._
- 1.10.1 _**Bun stdout workaround.** Bun's native `console.log` to a subprocess-piped stdout
  silently drops data and stalls the reader under concurrent load (a Bun defect; Node and Deno are
  unaffected) — the root cause of the `tape-six-proc` `test:proc:bun` hang that surfaced after
  1.10.0. The bug is in the **child write side**, not the parent read: a probe confirmed Bun's
  `console.log` bypasses `process.stdout` entirely via a separate native fd path, while
  `process.stdout.write` and `Bun.write` stay reliable. The base `Reporter` gains a `writeOut(...)`
  helper that routes through `process.stdout.write` on Bun and keeps the proven `console.log` path
  on Node/Deno; the three plain-text reporters that emit records — `JSONLReporter` (the `proc` data
  plane), `MinReporter`, and `TapReporter`'s no-color sink — now write through it. `TTYReporter`
  already wrote via `process.stdout` and is unchanged. Validated: tape-six's own suite passes on
  Node and Bun, and the full `tape-six-proc` `test:proc:bun` suite (previously a deterministic hang)
  passes. The fix is a workaround — the underlying defect is Bun's; the upstream filing is deferred
  until after Bun's in-progress Zig→Rust rewrite ships._
- 1.10.0 _**Worker control channel** — a one-command control plane (runner → worker `terminate`)
  that closes the loop the runner/reporter previously lacked. **`failOnce` / bail-out now stop
  in-flight workers**, not just stop scheduling new files: `EventServer.destroyTask(id, reason)`
  (`reason ∈ done | failOnce | timeout`) delivers `terminate` per transport, and the abort-all
  trigger keys off the **raw** incoming `stopTest` / `bail-out` so a buffered worker's failure
  aborts the rest immediately. Child-side `Reporter.terminate()` arms `stopTest` + fires the abort
  signal and is **remembered**, so a test starting after the terminate also stops at its first
  assertion (closes the startup race). **Optional per-worker deadline** `TAPE6_WORKER_TIMEOUT` (ms,
  default `0` = off) — the enforcement the per-test `timeout` option lacks: it stops a worker whose
  test ignores `t.signal` and never settles. Termination **drains cooperatively** (cleanup hooks
  run, output flushes) then force-kills after `TAPE6_GRACE_TIMEOUT` ms (default `5000`) where the
  transport allows — `par` → `worker.terminate()`, `proc` → process kill, driver-backed browser →
  driver closes the page/context. Verified firing identically across `par` (node/bun/deno), `seq`,
  and `proc`; the standalone-browser iframe gets cooperative drain via `postMessage` but no in-page
  force-kill (a DOM-free Web-Worker worker is the future backstop). As a side effect this closes the
  Bun stdout-flush race (parent-driven child exit reads `end` before requesting exit). Provider
  halves shipped alongside in `tape-six-proc`, `tape-six-puppeteer`, and `tape-six-playwright`; each
  provider's cooperative-drain goes live once it depends on this release. **Docs:** new
  [`dev-docs/worker-control-channel.md`](https://github.com/uhop/tape-six/blob/27f25073c4c7e671ca3b4851624d4ea1c3f2a289/dev-docs/worker-control-channel.md)
  design note; wiki `Supported flags` (`O` flag) and `tape6` utility (env vars) updated; AI docs
  (`AGENTS.md`, `llms.txt`, `llms-full.txt`, `ARCHITECTURE.md`) carry the channel + env vars.
  **Internal:** `@types/node` bumped to `^25.9.1`._
- 1.9.0 _New features around tester behavior and extensibility. **`t.plan(n)`** records the expected
  direct-assertion count and emits a `# plan != count: expected N, ran M` TAP comment at test end on
  mismatch — diagnostic only, doesn't fail the test. Subtest assertions don't count toward the
  parent's plan (a new internal `State.localAsserts` counter tracks direct-only). Validates input
  (non-negative integer, throws `TypeError` otherwise). **`registerTesterMethod(name, fn)`** is the
  new public registrar for plugins: idempotent for the same function (so per-file plugin imports
  don't fail), throws on collision with a different function (so plugin name conflicts surface
  loudly at registration time). `Tester` is now declared as an `interface` in `index.d.ts` precisely
  so plugin packages can use TS module augmentation without restating the full class shape. The
  built-in `t.OK()` evaluator (`src/OK.js`) was refactored to use the new registrar and stands as
  the in-tree worked example. **3rd-party library catalog** — three new wiki pages cover BYO
  patterns: assertion libraries (`node:assert`, `chai`, `expect`) with browser-test importmap
  snippets, mock libraries (`node:test` mock + `sinon`), and property-based testing (`fast-check`).
  All examples were verified in throwaway projects off-repo. **Writing plugins** — new wiki page
  with a `t.spawnBin()` worked example and a per-file installation table covering the
  runner-isolation models (`tape6-seq` shared / `tape6` workers / `tape6-proc` from sister package
  `tape-six-proc` subprocesses / browser iframes); plugins must be imported in every test file that
  uses them. **Internal**: `chai` and `@types/chai` removed from devDependencies (CI smoke-test of
  the `AssertionError` path now lives in `tests/cli/test-assert.js` using `node:assert`); new
  `tests/node/test-mock.js` exercises `node:test` mock pinned via a new `tape6.node` config section
  in `package.json`; `tests/test-describe.js` migrated off chai to native `t.*`;
  `tests/manual/test-chai.js` kept as a hand-runnable visual demo. `jsconfig.json` updated to drop
  the deprecated `baseUrl` (TS 7.0 ready); `paths` now resolves relative to the config file's
  directory — Bun's path resolution still works._
- 1.8.0 _Added two subpath modules for HTTP-shaped test fixtures. **`tape-six/server`** ships
  `withServer(serverHandler, clientHandler, opts?)` for per-test scoped servers,
  `startServer(server, opts?)` as a procedural primitive that races `'listening'` vs `'error'`
  (port-busy rejects rather than hangs), and `setupServer(serverHandler, opts?)` which registers
  `beforeAll`/`afterAll` and returns a live-getter handle for suite-shared servers. Cross-runtime
  via `node:http` (Node, Bun, Deno; not for browsers). **`tape-six/response`** ships
  `asText`/`asJson`/`asBytes`/`header`/`headers` reading helpers that work uniformly with both W3C
  `Response` (fetch results) and Node `http.IncomingMessage`. Internal: `bin/tape6-server.js`
  migrated to use `startServer` and `process.exitCode`. Added `types: ["node"]` to `tsconfig.json`
  (required by `module: "Node16"` to load `@types/node`). `node:` protocol prefix now consistently
  used for all Node built-in imports._
- 1.7.14 _Updated vendored `deep6` from 1.1.x to 1.2.0. Notable upstream changes: added `URL` object
  support (new unifier, walker, cloner, and processors), added named exports alongside default
  exports, added a fast path for naked objects, performance optimizations across the unifier,
  improved TypeScript typings, expanded test reorganization, and removed the CommonJS build (`deep6`
  is now ESM-only). All `tape-six` consumer-facing APIs are unchanged — this release only refreshes
  the vendored copy under `src/deep6/`._
- 1.7.13 _Replaced `process.exit()` / `Deno.exit()` with `process.exitCode` in all test runners
  (`tape6-node`, `tape6-bun`, `tape6-deno`, `tape6-seq`) and `index.js` to allow graceful stdout
  flushing before exit. Added `isCli` helper in `index.js`. Updated dev dependencies (`typescript`
  5.9→6.0). Updated GitHub Actions (`actions/checkout` 4→6, `actions/setup-node` 4→6,
  `github/codeql-action` 3→4). Added CI workflow._
- 1.7.12 _Added `--help`/`-h` and `--version`/`-v` options to all CLI utilities. Added
  `printFlagOptions()` to display flag documentation in help output. Updated CLI documentation._
- 1.7.11 _Documentation consistency: added missing sequential test commands (`test:seq:bun`,
  `test:seq:deno`) to `AGENTS.md`, `ARCHITECTURE.md`, and agent rule files. Fixed stale `ts-test`
  glob reference in `prompts/write-test.md`. Added test-writing clarifications._
- 1.7.10 _Switched shipped consumer artifacts from Windsurf workflows (`workflows/`) to
  vendor-neutral Agent Skills (`skills/`) following the [agentskills.io](https://agentskills.io)
  open standard. Improved CommonJS import documentation: named import
  `const {test} = require('tape-six')` is now explicitly recommended._
- 1.7.9 _Merged `ts-tests/` into `tests/`. Fixed `.d.ts` typing errors exposed by
  `skipLibCheck: false`. Added `ts-check` to CI. Removed standalone `ts-test` scripts._
- 1.7.8 _Bug fix: flush stdout before exit in Deno runners to prevent truncated output caused by
  async `process.stdout.write()` in Deno's Node compat layer._
- 1.7.7 _Bug fix: `tape6-server` now normalizes paths to Posix format for web clients on Windows.
  Documented `--flags=FO` option form._
- 1.7.6 _Bug fix: `processArgs` now stores option values under canonical names instead of alias
  names. Removed dead code in `processArgs`. Added missing `TAPE6_MIN` to `TESTING.md`._
- 1.7.5 _Refactored CLI runners to use shared initialization from `config.js`. Added `--info` option
  to print current configuration without running tests. Renamed `dontCaptureConsole` to
  `noConsoleCapture`. Flags are now written back to the environment for worker processes._
- 1.7.4 _Bug fixes: uncaught exception handlers now terminate the process immediately, added
  `suppressStopTest` to reporter `report()` methods, `EventServer` suppresses `StopTest` when
  replaying retained events, removed dead code in TestWorkers._
- 1.7.3 _Bug fixes: corrected bail-out event mapping in reporters, fixed Deno worker env var name,
  fixed BypassReporter abort delegation, added missing `type: 'assert'` to exception reports,
  corrected default messages for deep loose equality asserts. Documentation: corrected and expanded
  wiki, README, and LLM docs. Removed dead code in MinReporter._
- 1.7.2 _Minor internal refactoring and fixes._
- 1.7.1 _Added AI support, added timeout to start test runners, fixed some bugs in the sequential
  test runner._
- 1.7.0 _New features: after/before hooks for tests, aliases for `suite()`, `describe()`, `it()`,
  `tape6-seq` &mdash; an in-process sequential test runner. Improvements: stricter monochrome
  detection, refactoring, bugfixes, updated dev dependencies and the documentation._
- 1.6.0 _New features: support for `AssertionError` and 3rd-party assertion libraries based on it
  like `node:assert` and `chai`, support for `console.assert()`, support for `signal` to cancel
  asynchronous operations, tests wait for embedded tests, improved reporting of errors, updated dev
  dependencies._
- 1.5.1 _Better support for stopping parallel tests, better support for "failed to load" errors._
- 1.5.0 _Internal refactoring (moved state to reporters), added type identification of values in the
  DOM and TTY reporters, multiple minor fixes._
- 1.4.5 _Internal: added flags support for custom test runners._
- 1.4.4 _Refreshed the lock file._
- 1.4.3 _Updated dev dependencies + a minor bugfix._
- 1.4.2 _Improved documentation._
- 1.4.1 _Added browser automation support._
- 1.4.0 _Added a high-level helper `OK()` for evaluating simple expressions._
- 1.3.5 _Minor improvements, better docs._
- 1.3.4 _Minor bugfixes and improvements._
- 1.3.3 _Added a way to hide console/streams output, better support for file tests, better TTY
  formatting._
- 1.3.2 _Internal refactoring (capture console calls), updated dependencies._
- 1.3.1 _Bugfix for web browser using JSONL reporter._
- 1.3.0 _Bugfixes, updated dependencies, new feature: proxied console calls._
- 1.2.0 _Updated dependencies + added an optional prefix for JSON lines._
- 1.1.2 _Updated dependencies._
- 1.1.1 _Technical re-release with the missing `index.d.ts` file._
- 1.1.0 _Added TypeScript support._
- 1.0.4 _Bugfix for platform-specific tests, old platforms, minor updates to accommodate Deno 2,
  updated dev deps._
- 1.0.3 _Minor update to accommodate changes in Bun and updated dev deps._
- 1.0.2 _Bugfix for Deno using the JSONL reporter._
- 1.0.1 _Technical release: added more links._
- 1.0.0 _The first official release._

# 0.x releases

- 0.12.3 _Technical release: exposed internal classes for external utilities._
- 0.12.2 _Fixed a minor serialization issue._
- 0.12.1 _Minor Deno-related refactoring, fixed the way tests are triggered._
- 0.12.0 _Removed data to avoid serializing non-serializable objects._
- 0.11.0 _Minor improvements to the server: temporary redirects, a hyperlink to the web app._
- 0.10.0 _Refactored test runners, refactored stopping tests on failure, added JSONL reporter, fixed
  bugs._
- 0.9.6 _Updated deps._
- 0.9.5 _Updated the lock file._
- 0.9.4 _Updated deps. Added test runners for Bun and Deno._
- 0.9.3 _Made TTY reporter work with non-TTY streams._
- 0.9.2 _Fixed Windows runner._
- 0.9.1 _More updates related to renaming `tape6` &rArr; `tape-six`._
- 0.9.0 _Initial release._
