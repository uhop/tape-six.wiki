<!-- markdownlint-disable single-title -->

# Individual tests

`tape-six` tests are directly executable with [deno](https://deno.land/).

Example:

```bash
deno run --allow-read --allow-hrtime tests/manual/test-three-tests.js
```

Don't forget to specify `--allow-all` so tests can be run, or individual permissions:

- `--allow-read` &mdash; so deno can read and load files from a file system, including JavaScript files.
- `--allow-hrtime` &mdash; so tests can use the high-resolution timer. This permission is optional. No need to specify it if you don't care about the exact time spent on individual tests.
  - This permission is obsolete in Deno 2 &mdash; high-resolution timer is always allowed.

That are all permissions required to run `tape-six`. If your code does something extra, like writing files, using the network, and so on, don't forget to specify those permissions as well.

If you are unclear about what permissions are required for your code please consult the documentation: [Deno's permissions](https://docs.deno.com/runtime/manual/basics/permissions).

# Running utilities

Running `tape6` (use one of):

```bash
tape6-deno

# workarounds for older (1.x) versions of Deno:
deno run -A `npx tape6 --self`
deno run -A `npx tape6-runner node`
```

**Warning:** `-A` allows everything. You may want to use the proper set of permissions.

Running `tape6-server`:

```bash
deno run --allow-read --allow-env --allow-net `npx tape6-server --self` --trace
deno run --allow-read --allow-env --allow-net `npx tape6-runner server` --trace
```
