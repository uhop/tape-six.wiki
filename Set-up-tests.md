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

Any other list in the configuration is a [named group](#named-groups), which runs only when you name
it.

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

[Lists of files](#lists-of-files) describes what you can write in a list.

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

### Named groups

_(Since the next release)_

A group is an entry of the configuration that holds a pattern or a list of patterns. Pick any name
for it that isn't one of the sections described earlier:

```json
{
  "tests": ["/tests/test-*.js"],
  "browser": ["/tests/browser/test-*.html"],
  "dom": ["/tests/dom/*.js", "/tests/events/*.js"]
}
```

`@dom` stands for the files of that group in any list: on the command line, in another group, or in
the `q` parameter of the [web application](./Utility-‐-tape6‐server#implementation-details).

```bash
npx tape6 '@dom' tests/test-dom.js  # the group and one more file
npx tape6 '!@dom'                   # the configured tests without the group
```

Quote the name. PowerShell reads a bare `@dom` as one of its variables, and Bash gives `!` a meaning
of its own.

The sections `tests`, `cli`, `browser`, `node`, `bun`, and `deno` are groups too. Each name stands
for its own list alone, so `@browser` doesn't include `tests`. `importmap` and `server` aren't
groups.

A `!` inside a group affects the files of that group, and nothing else in the list that names it. A
run with no list joins its lists into one, so there a `!` in `tests` also removes files that `cli`,
`node`, or `browser` added.

### Lists of files

A list on the command line, in the configuration, or in the `q` parameter can hold the following
entries:

| Entry                | What it stands for                                                        |
| -------------------- | ------------------------------------------------------------------------- |
| `tests/test-a.js`    | A file. Paths start at the project's root, with or without a leading `/`. |
| `tests/**/*.js`      | The files that match a pattern.                                           |
| `tests/dom`          | The configured test files in that folder.                                 |
| `@dom`               | The files of a [group](#named-groups).                                    |
| `!` before any entry | Removes the files of that entry from what the list has so far.            |

_(Since the next release)_ Folders, groups, and the following rules:

- The runtime finds the files of a pattern. Patterns can use `*`, `**` for any depth of folders,
  `?`, `[ab]`, and `{a,b}`. They don't match a name that starts with a dot, and they skip
  `node_modules`, unless the pattern names it.
- A name that exists is taken as it is, so `tests/[id].js` finds that file.
- To name a file that starts with `@` or `!`, start with `./`, as in `./@name.js`.
- On the command line and in `q`, a list that starts with `!` starts from the configured tests.
- The lists that run by default, such as `tests`, can't hold a folder. Use a pattern there, such as
  `/tests/dom/*.js`.

The run exits with `1` before its first test, and names every wrong entry, when a list has a file,
folder, or group that doesn't exist, a folder with no configured tests, or a group that contains
itself. A pattern that matches nothing isn't an error while the list finds other files.

Patterns need Node 22, Bun 1.2.2, Deno 2.4, or a later version. Node before 22.17, and Node 24.0,
print a warning that `glob` is experimental. On Node before 22.19 or 24.6, and on Deno before 2.7, a
pattern with `**` fails when a folder it enters has a symbolic link to a file.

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
