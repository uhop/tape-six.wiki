<!-- markdownlint-disable-next-line first-line-heading -->

The main utility of the package is `tape6`. It runs individual files using separate threads.

There are companion utilities that can be very useful as well:

- `tape6-seq` &mdash; an in-process sequential test runner described below.
  - Can be faster than `tape6` because no need to spin up a thread.
  - Doesn't run tests in parallel so global updates do not affect other tests.
- [`tape6-proc`](Utility-‐-tape6‐proc) &mdash; a process-based test runner that runs each test file
  in its own subprocess.
  - Useful when your tests modify globals that can affect other tests when they are running in
    parallel.

# Usage

Assuming that the tests are properly configured (see [Set-up tests](./Set-up-tests)), it can be
invoked without arguments:

```bash
npx tape6
```

Most projects can configure special commands for that in their `package.json`. Example:

```jsonc
{
  // ...
  "scripts": {
    "test": "tape6 --flags FO",
    "start": "tape6-server --trace"
  }
  // ...
  "tape6": {
    "tests": ["/tests/test-*.*js"],
    "importmap": {
      "imports": {
        "tape-six": "/node_modules/tape-six/index.js",
        "tape-six/": "/node_modules/tape-six/src/",
        "my-package": "/index.js",
        "my-package/": "/src/"
      }
    }
  }
}
```

With this configuration `tape6` can be invoked as:

```bash
npm test
```

## Exit status

`tape6` exits with `0` when every test passed and with `1` when the run failed: a failed assertion
outside a `todo` test, a bail-out, a test file that throws while loading or declares no tests, a
file that starts no test within [`TAPE6_WORKER_START_TIMEOUT`](#tape6_worker_start_timeout), a
worker stopped by [`TAPE6_WORKER_TIMEOUT`](#tape6_worker_timeout), or no test files found (see
[Configuring tests](./Set-up-tests) for what that message lists). A test file run directly
(`node tests/test-foo.js`) exits the same way. To tell whether a run passed, check this status. A
pipe such as `npm test | tail` reports the status of `tail`, so read the status apart from the
output (`npm test; echo "exit=$?"`) or set `pipefail` in the same command:
`set -o pipefail; npm test | tail; echo "exit=$?"`.

Each reporter also marks the end of the run:

- TTY &mdash; the summary line starts with ♥️ when the run passed and with ⛔ when it failed. A
  bail-out stops the run without a failed assertion, so its summary reads `failed: 0` next to ⛔.
- TAP &mdash; `# ok` or `# not ok` near the end.
- MIN &mdash; the last line ends with `Fail: false` or `Fail: true`.
- JSONL &mdash; the last event, `{"type":"end","test":0,…}`, carries `"fail":false` or
  `"fail":true`.

# Configuring `tape6`

The utility can be invoked like that:

```bash
tape6 [options...] [tests...]
```

The options can be one of the following:

- `--flags FLAGS`, `-f FLAGS` &mdash; sets the flags to use. See [TAPE6_FLAGS](#tape6_flags) below
  for details.
- `--par N`, `-p N` &mdash; sets the number of parallel tests to run. See [TAPE6_PAR](#tape6_par)
  below for details.
- `--filter TEXT` &mdash; runs only the tests whose names contain the text. See
  [TAPE6_FILTER](#tape6_filter) below for details. _(Since the next release)_
- `--info` &mdash; prints the current configuration (runtime, reporter, flags, parallelism, resolved
  files) and exits without running tests.
- `--self` &mdash; prints its path to `stdout` and quits. It is used for scripting to avoid some
  problems with particular runtime environments.
- `--help`, `-h` &mdash; shows the help message and exits.
- `--version`, `-v` &mdash; shows the version and exits.

Options that take a value accept both `--flags FO` (space-separated) and `--flags=FO`
(`=`-separated) forms.

> **Note:** the `=` form does not support shell-style quoting of the value (e.g. `--flags="FO"`
> won't work as expected). Use the space-separated form when values need quoting: `--flags "FO"`.

All other arguments are treated as test files: names, patterns, folders, and
[named groups](./Set-up-tests#named-groups). If files are specified they are used as tests.
Otherwise, the tests are taken from the configuration. For what an argument can hold, see
[Lists of files](./Set-up-tests#lists-of-files).

## Examples

Running all configured tests:

```bash
npm test
```

Running an individual test:

```bash
npm test -- tests/test-general.js
```

Running specific files:

```bash
npm test -- tests/test-general.js tests/test-async.js
```

Running specific tests using a glob pattern:

```bash
npm test -- tests/special/test-*.js
```

## Environment variables

`tape6` supports environment variables starting with `TAPE6_` to configure certain aspects of the
test harness.

### `TAPE6_FLAGS`

`TAPE6_FLAGS` is a string of characters, which serves as flags. See
[Supported flags](./Supported-flags) for details.

### `TAPE6_PAR`

`TAPE6_PAR` is a number of parallel tests to run. The default is 0.

If this setting is not a positive number,
[navigator.hardwareConcurrency](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/hardwareConcurrency)
value is used.

This settings is used only by command-line test harness. It is ignored when running individual test
files, or in a browser.

On Node, you can also speed up a large suite with a
[compile cache](Environment-‐-Node#compile-cache-for-large-suites).

Example:

```js
TAPE6_PAR=2 tape6
// the same as:
// tape6 --par 2
```

### `TAPE6_FILTER`

_(Since the next release)_

`TAPE6_FILTER` is a text that picks tests by name, so you can run one test of a slow file without
editing the file. The default is empty: all tests run.

```bash
TAPE6_FILTER='last line' node tests/test-general.js

# the same with a runner, which works in any shell:
npx tape6 --filter 'last line' tests/test-general.js
```

- The filter picks top-level tests whose names contain the text, with case respected. A matching
  test runs with its embedded tests. You can't pick an embedded test by itself.
- The report ends with a line such as `filter "last line": 1 of 7 tests matched`, which tells a
  partial run from a full one.
- When no name matches in any file, the run fails with `No test matches "last line"`.
- A file with no match runs none of its hooks. A matching test marked `skip` counts as a match.
- `--filter` wins over the variable. An empty text turns the filter off.
- [tape6-server](./Utility-‐-tape6‐server) and the browser drivers use neither.
- A test that starts `tape-six` in another process passes the variable on, unless the test clears
  it.

### `TAPE6_TAP`

This setting forces the use of [TAP](https://en.wikipedia.org/wiki/Test_Anything_Protocol) reporter.
Any non-empty string is accepted. The default is empty.

It is ignored by tests running in the browser.

Example:

```js
TAPE6_TAP=y node tests/test-general.js
```

### `TAPE6_JSONL`

This setting forces the use of [JSONL](https://jsonlines.org/) reporter. Any non-empty string is
accepted. The default is empty.

It is ignored by tests running in the browser.

It is used mostly for postprocessing of test results. See [tape6-proc](Utility-‐-tape6‐proc), which
reads it from each test process.

Each event is one JSON object on its own line. A test's `end` event carries `fail`, `skip`, `todo`,
and `diffTime`, the test's duration in milliseconds, so the output is the machine-readable source
for per-test outcome and timing. On the command line this variable is the only way to select the
JSONL reporter: the `J` flag applies to the web application only.

Example:

```js
TAPE6_JSONL=y node tests/test-general.js
```

### `TAPE6_MIN`

This setting forces the use of a minimal reporter that logs basic test events. Any non-empty string
is accepted. The default is empty.

It is ignored by tests running in the browser.

Example:

```js
TAPE6_MIN=y node tests/test-general.js
```

### `TAPE6_GRACE_TIMEOUT`

When the runner asks a worker to stop (on a `failOnce`/bail-out, or when a worker deadline expires),
the worker first drains cooperatively — it runs its cleanup hooks (`afterEach`/`afterAll`) and
flushes output. `TAPE6_GRACE_TIMEOUT` is the number of milliseconds the runner waits for that drain
before force-killing the worker. The default is `5000`.

A stopped test unwinds at its next assert. When that assert runs in a callback outside the test's
promise chain, the worker stops waiting for the test, runs the cleanup hooks, and ends.

A force-killed worker never gets to report its own ending, so the runner closes out the tests it
left open. The report stays balanced and the run still finishes with its usual summary and exit
code.

It is used only by the command-line test harness running parallel (or process) workers.

Example:

```js
TAPE6_GRACE_TIMEOUT=10000 tape6
```

### `TAPE6_WORKER_START_TIMEOUT`

The number of milliseconds a file has to start its first test. The default is `30000`.

A file can get stuck before its first test, for example when its top level waits for a server that
never answers. When the limit runs out, the runner stops that file and fails it with
`No tests started in <n>ms`. The files after it still run. With fail-once (`O`) on, the limit stops
the run like any other failure.

The limit counts from the start of the file's worker or process, or from the moment its page is
ready in a browser. If a file needs longer to load, raise the limit. A slow `beforeAll` doesn't
count against it, because the file has started by then.

A file that loads and registers no test fails sooner, with `No tests found`. By default, `tape6` and
`tape6-seq` wait five seconds for a late test after the file loads. When you set this variable, the
limit that you set applies instead.

[`tape6-seq`](#tape6-seq) can't stop a file whose code blocks the process, such as an endless loop.

Example:

```js
TAPE6_WORKER_START_TIMEOUT=60000 tape6
```

### `TAPE6_WORKER_TIMEOUT`

A per-file wall-clock budget in milliseconds, counted from the file's first report, so the time to
load the file doesn't use it up. On expiry the runner stops that worker (drain, then force-kill
after `TAPE6_GRACE_TIMEOUT`). The default is `0` (disabled).

This complements the per-test `timeout` option: the per-test timeout fails the test, aborts
`t.signal`, and stops waiting for it, but its code keeps running, while `TAPE6_WORKER_TIMEOUT` can
stop a worker whose test ignores `t.signal` and never settles.

A file that reaches its deadline fails with `Terminated after <n>ms`, whether its worker stops on
its own or has to be killed. The files after it still run. With fail-once (`O`) on, the deadline
stops the run like any other failure.

[`tape6-seq`](#tape6-seq) runs all files inside the runner's process, so it has no worker to kill:
its deadline stops a test at its next assert or when it honors `t.signal`, and a test that does
neither runs on, holding up the run. To stop a hung test, use `tape6` or
[`tape6-proc`](Utility-‐-tape6‐proc).

Example:

```js
TAPE6_WORKER_TIMEOUT=30000 tape6
```

### TTY and other reporters

If no `TAPE6_TAP`, `TAPE6_JSONL`, or `TAPE6_MIN` is set, the TTY reporter is used by default.

Browser tests use a special web application to display the test results in the browser. If the web
application is not used and the `J` flag is not set, the TAP reporter is used by default. Otherwise,
the JSONL reporter is used.

# Implementation details

Technically, `tape6` is an executable command-line utility, which is set to be executed with the
current Node. It is nothing more than a dispatcher: it detects the runtime environment and starts
the proper test harness: `tape6-node`, `tape6-deno`, or `tape6-bun`. Those utilities can be invoked
directly.

Example of `package.json`:

```jsonc
{
  "scripts": {
    "test": "tape6 --flags FO",
    "test:node": "tape6-node --flags FO",
    "test:bun": "tape6-bun --flags FO",
    "test:deno": "tape6-deno --flags FO"
  }
}
```

With scripts like above you can test your project in different environments:

```bash
npm test
npm run test:bun
npm run test:deno
```

## Deno

If you want to specify detailed permissions, use `deno run ...` variant instead:

```json
{
  "scripts": {
    "test:deno": "deno run --allow-read --allow-env --allow-net `npx tape6 --self` --flags FO"
  }
}
```

Now you know why we need the `--self` flag.

## Environment-specific notes

- [Node](./Environment-‐-Node)
- [Bun](./Environment-‐-Bun)
- [Deno](./Environment-‐-Deno)

## Test environment

All environments use [Worker](https://developer.mozilla.org/en-US/docs/Web/API/Worker) to run tests.
Deno and Bun use standard web workers. Node uses
[worker threads](https://nodejs.org/api/worker_threads.html).

If you like to run tests in separate processes, use [tape6-proc](Utility-‐-tape6‐proc).

# `tape6-seq`

`tape6-seq` is an in-process sequential test runner. It runs tests one by one in the same process.
This can be faster than `tape6` because no need to spin up a thread. It doesn't run tests in
parallel so global updates do not affect other tests.

It supports the same options and configuration as `tape6`. Its
[`TAPE6_WORKER_TIMEOUT`](#tape6_worker_timeout) cannot stop a test that ignores `t.signal`, since
there is no separate worker to kill.

By default, `tape6-seq` runs using Node. If you want to run it with Bun or Deno, use the following
commands:

```jsonc
// a fragment of package.json
{
  "scripts": {
    "test:seq:bun": "bun run `npx tape6-seq --self` --flags FO",
    "test:seq:deno": "deno run -A `npx tape6-seq --self` --flags FO"
  }
}
```
