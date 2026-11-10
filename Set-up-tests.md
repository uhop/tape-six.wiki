# Configuring tests

To determine what tests to run and how to access them the test harness uses the following algorithm:

1. In the current directory it tries to read `tape6.json` file.
2. If it is not present, it tries to read `tape6` section of `package.json` file.
3. Otherwise it assumes the default value:
   ```json
   {
     "tests": ["/tests/test-*.js", "/tests/test-*.mjs"],
     "cli": ["/tests/test-*.cjs"]
   }
   ```

When the configuration snippet is found, it is used to configure the test harness:

1. We start with an empty list of patterns.
2. A type-related subsection is read. It can be one of the following: `node`, `deno`, `bun`, or
   `browser` depending on the type of the test harness. If present, it is added to the list of
   patterns.
3. If the type is not `browser`, a `cli` subsection is read. If it is present, it is added to the
   list of patterns.
4. A `tests` subsection is read. If it is present, it is added to the list of patterns.
5. A browser reads the `importmap` section. It is used to configure the browser test harness.

Patterns given on the command line replace the configured ones. This holds for every runner and for
the browser drivers `tape6-puppeteer` and `tape6-playwright`. When the patterns match no file, the
run exits with `1` and lists the patterns and where they came from: the command line, `tape6.json`,
the `tape6` section of `package.json`, or the default patterns. A pattern that arrived with its
quotes is marked, since a Windows shell can pass single quotes on. In npm scripts, quote patterns
with escaped double quotes:

```json
{
  "scripts": {
    "test": "tape6 --flags FO \"/tests/test-*.js\""
  }
}
```

`importmap` is the standard import map used in browser tests. See
[importmap](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap) for
more details.

If your browser tests import third-party libraries (`chai`, `sinon`, `fast-check`, etc.), each one
needs its own entry pointing at the installed copy in `node_modules`. See the per-library examples
in [3rd-party assertion libraries](./3rd‐party-assertion-libraries),
[mock libraries](./3rd‐party-mock-libraries), and
[property-based testing](./3rd‐party-property-based-testing).

Example of `tape6.json` or the `tape6` section of `package.json`:

```json
{
  "tests": ["/tests/test-*.*js"],
  "importmap": {
    "imports": {
      "tape-six": "../index.js",
      "tape-six/": "../src/"
    }
  }
}
```

The example above is taken from `package.json` of `tape-six`.

### Per-runtime sections

When a test depends on a runtime-specific built-in module (or one whose cross-runtime compatibility
you don't trust), pin it to the runners that support it via the `node` / `bun` / `deno` / `browser`
sections. The pattern resolution rules from the start of this page combine the runtime-specific
section with `cli` (for non-browser runners) and `tests` (for everyone), so a Node-only test is
invisible to Bun and Deno.

Example: `node:test` mock (`mock.fn`, `mock.method`, `mock.timers`) is fully implemented in Node,
partially in Deno (no timers), and not at all in Bun. Pinning the test file to the `node` section
keeps the rest of the suite green on Bun and Deno:

```jsonc
{
  "tape6": {
    "tests": ["/tests/test-*.js"],
    "cli": ["/tests/cli/test-*.js"],
    "node": ["/tests/node/test-*.js"]
  }
}
```

Tape-six itself does this for `tests/node/test-mock.js`.

Example of `tape6` section of `package.json` with tests for different environments:

```json
{
  "tape6": {
    "tests": ["/tests/test-*.*js"],
    "cli": ["/tests/test-*.cjs"],
    "node": ["/tests/node/test-*.js"],
    "bun": ["/tests/bun/test-*.js"],
    "deno": ["/tests/deno/test-*.js"],
    "browser": ["/tests/browser/test-*.html"],
    "importmap": {
      "imports": {
        "tape-six": "/node_modules/tape-six/index.js",
        "tape-six/": "/node_modules/tape-six/src/"
      }
    }
  }
}
```

## Types of test files

Any JavaScript files can be used as test files. It includes files with the following extensions:
`.js`, `.cjs`, `.mjs`.

All modern runtimes (Node, Bun, Deno) support running TypeScript files directly without
transpilation. It includes files with `.ts`, `.cts`, `.mts` extensions. Browsers cannot handle
TypeScript files directly.

Browsers can support HTML files, which can be loaded in an `iframe`. Otherwise they can load
JavaScript files as ES modules. CommonJS modules are not supported.

# Running tests

When tests are properly configured, they can be run using the following commands (a snippet from
`package.json`):

```json
{
  "scripts": {
    "test": "tape6 --flags FO",
    "test:node": "tape6-node --flags FO",
    "test:bun": "tape6-bun --flags FO",
    "test:deno": "tape6-deno --flags FO",
    "test:deno-alt": "deno run --allow-read --allow-env --allow-run `tape6-runner main` --flags FO",
    "test:server": "tape6-server --trace"
  }
}
```

The scripts above allow running tests in different environments. `test:deno-alt` shows how to
specify detailed permissions for Deno. They can be used like that:

```bash
npm test              # Node
npm run test          # Node
npm run test:node     # Node
npm run test:bun      # Bun
npm run test:deno     # Deno
npm run test:deno-alt # Deno
```

`npm run test:server` starts a server that serves tests and the `tape6` web application for
browsers. You can navigate to the shown URL (by default `http://localhost:3000`) or use a script
based on tools like [Puppeteer](https://pptr.dev/) or [Playwright](https://playwright.dev/). An
example script for Puppeteer can be found in [Environment: Browsers](./Environment-‐-Browsers).
