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
