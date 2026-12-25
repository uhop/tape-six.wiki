<!-- markdownlint-disable-next-line first-line-heading -->

`tape6-proc` runs each test file in its own subprocess and supports TypeScript natively without
transpilation. Use it when tests have to modify globals or use single-threaded binary extensions.

# Usage

With tests properly configured (see [Set-up tests](Set-up-tests)), it can be invoked without
arguments:

```bash
tape6-proc
```

`tape6-proc` follows the same conventions as [tape6](Utility-‐-tape6) and accepts the same
arguments.

# Configuring `tape6-proc`

`tape6-proc` supports the same configuration as [tape6](Utility-‐-tape6).

Additionally, it supports the following options:

- `--runFileArgs ARGS` &mdash; sets the arguments to pass to the interpreter running test files.
  - Shortcut: `-r ARGS`.
  - This flag can be used multiple times.
- `--info` &mdash; prints runtime, reporter, parallelism, flags, and test files, then exits.
- `--help` (`-h`) &mdash; show help message and exit.
- `--version` (`-v`) &mdash; show version and exit.

Options that take a value accept both `--flags FO` (space-separated) and `--flags=FO`
(`=`-separated) forms.

> **Note:** the `=` form does not support shell-style quoting of the value (for example,
> `--flags="FO"` won't work as expected). Use the space-separated form when values need quoting:
> `--flags "FO"`.

The `--runFileArgs` option is mainly used with Deno to pass permissions to spawned test files.

For example, to add `-A` (`--allow-all` permissions):

```bash
deno run -A `tape6-proc --self` --runFileArgs -A
```

Use it multiple times for fine-grained permissions:

```bash
deno run -A `tape6-proc --self` -r --allow-read -r --allow-env
```

# Stopping tests early

`tape6-proc` talks to each test process over a control channel (the child's stdin), so it can stop a
worker mid-run &mdash; not just stop launching new files.

- **Fail once.** With the `O` flag (`--flags O`), the first failure stops the run _and_ drains the
  test files still in flight. Each running test is cancelled at its next assertion, its `t.signal`
  fires, and its cleanup hooks (`finally` / `afterEach` / `afterAll`) run before the process exits.

  ```bash
  tape6-proc --flags FO
  ```

- **Start limit.** A file has 30 seconds to start its first test. A file that doesn't, such as one
  whose top level waits forever, is stopped and fails with `No tests started in <n>ms`. To change
  the limit, set [`TAPE6_WORKER_START_TIMEOUT`](Utility-‐-tape6#tape6_worker_start_timeout)
  (milliseconds):

  ```bash
  TAPE6_WORKER_START_TIMEOUT=60000 tape6-proc --flags FO
  ```

- **Per-worker time limit.** Set `TAPE6_WORKER_TIMEOUT` (milliseconds) to give each worker a
  wall-clock budget, counted from the file's first report. On expiry the worker is terminated the
  same way a failure drains it, and the file fails with `Terminated after <n>ms`, whether the child
  stops on its own or is killed. The files after it still run, unless fail-once (`O`) is on.
  Disabled by default (`0`).

  ```bash
  TAPE6_WORKER_TIMEOUT=30000 tape6-proc --flags FO
  ```

- **Grace period before force-kill.** After asking a worker to stop, the runner waits
  `TAPE6_GRACE_TIMEOUT` milliseconds (default `5000`) for it to drain and exit, then force-kills it:
  it sends `SIGTERM`, and `SIGKILL` if the process is still running after the same period again.
  Raise it if your cleanup hooks need longer (tearing down servers, containers, temp dirs); a test
  that ignores its signal entirely is force-killed once the grace period elapses.

  ```bash
  TAPE6_GRACE_TIMEOUT=15000 tape6-proc --flags FO
  ```

A test process that exits without finishing its report fails with the reason it exited: a non-zero
exit code, a signal, a timeout, or `exited mid-test` when it quit with a test still open. A file
that registers no tests fails with `No tests found`, as under the other runners, and a process that
exits after a fail-once stop or a bail-out adds no failure of its own.

# Implementation details

By default, `tape6-proc` runs under Node. To use it with Bun or Deno, use the `--self` flag to get
the script path:

```jsonc
{
  "scripts": {
    "test": "tape6-proc --flags FO",
    "test:node": "tape6-proc --flags FO",
    "test:bun": "bun run `tape6-proc --self` --flags FO",
    "test:deno": "deno run -A `tape6-proc --self` --flags FO -r -A"
  }
}
```

Then test in different environments:

```bash
npm test
npm run test:bun
npm run test:deno
```

## Test environment

All runtimes spawn child processes through `node:child_process`, which Node, Bun, and Deno implement
alike.

## Moving from `tape-six-proc`

`tape6-proc` used to ship as the separate package
[tape-six-proc](https://www.npmjs.com/package/tape-six-proc). To move, remove `tape-six-proc` from
your dependencies in the same change that updates `tape-six`. The command name stays the same, so
your scripts need no changes.
