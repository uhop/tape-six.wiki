<!-- markdownlint-disable single-title -->

# Individual tests

`tape-six` tests are directly executable with [bun](https://bun.sh/).

Example (use one of):

```bash
bun tests/manual/test-three-tests.js
bun run tests/manual/test-three-tests.js
```

# Running utilities

Running `tape6` (use one of):

```bash
tape6-bun
bun run `npx tape6 --self`
bun run `npx tape6-runner bun`
```

Running `tape6-server`:

```bash
bun run `npx tape6-server --self` --trace
bun run `npx tape6-runner server` --trace
```
