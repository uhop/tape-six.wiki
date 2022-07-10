`tape-six` tests are directly executable with [deno](https://deno.land/).

Example:

```bash
deno run --allow-read --allow-hrtime tests/manual/test-three-tests.js
```

Don't forget to specify `--allow-all` so tests can be run, or individual permissions:

* `--allow-read` &mdash; so deno can read and load files from a file system, including JavaScript files.
* `--allow-hrtime` &mdash; so tests can use a high-resolution timer. This permission is optional. No need to specify it if you don't care about the exact time spent on individual tests.

That are all permissions required to run `tape-six`. If your code does something extra, like writing files, using the network, and so on, don't forget to specify those permissions as well.

If you are unclear about what permissions are required for your code please consult the documentation: [Deno's permissions](https://deno.land/manual/getting_started/permissions).