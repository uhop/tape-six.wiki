<!-- markdownlint-disable single-title -->
# Individual tests

`tape-six` tests are directly executable with [bun](https://bun.sh/).

Example:

```bash
bun tests/manual/test-three-tests.js
```

# Running utilities

Running `tape6`:

```bash
bun ./bin/tape6.js --flags FO
```

**Warning**: unfortunately it wouldn't run because as of this writing (5/8/2024) Bun does not implement `node:cluster`.

Running `tape6-server`:

```bash
bun ./bin/tape6-server.js --trace
```
