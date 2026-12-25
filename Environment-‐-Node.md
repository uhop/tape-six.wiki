<!-- markdownlint-disable single-title -->

# Individual tests

`tape-six` tests are directly executable with [node](https://nodejs.org/).

Example:

```bash
node tests/manual/test-three-tests.js
```

# Running utilities

Running `tape6` (use one of):

```bash
tape6
tape6-node
node `npx tape6 --self`
node `npx tape6-runner node`
```

Running `tape6-server` (use one of):

```bash
tape6-server --trace
node `npx tape6-server --self` --trace
node `npx tape6-runner server` --trace
```

# Compile cache for large suites

Every test file runs in its own worker or process, so each one compiles the modules that it imports
again. In a suite with many files, that work adds up. Node can keep the compiled code on disk and
reuse it. To turn this cache on for a run, set
[`NODE_COMPILE_CACHE`](https://nodejs.org/api/module.html#module-compile-cache) to a folder:

```bash
NODE_COMPILE_CACHE="$PWD/node_modules/.cache/node-compile" tape6
```

The variable works the same way with [`tape6-proc`](Utility-‐-tape6‐proc) and with a test file that
you run directly.

For example, a suite of 296 TypeScript files took 102 seconds with the cache and 120 seconds without
it. It ran under `tape6-proc` with 4 CPUs on Node 26. The saving depends on how much time your suite
spends on loading modules, so compare a run with the cache and a run without it.

When you use the cache:

- Give the folder as an absolute path. With a relative path, a test that starts Node in another
  folder creates a second cache there.
- Expect the first run to fill the cache. Another version of Node typically can't reuse it.
- Turn the cache off when you measure test coverage, because it can make the coverage less precise.
  If the variable is set in your environment, add `NODE_DISABLE_COMPILE_CACHE=1` to that run.
