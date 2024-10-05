<!-- markdownlint-disable single-title -->
# Environment variables

`tape-six` supports environment variables starting with `TAPE6_` to configure certain aspects of
the test harness.

## `TAPE6_FLAGS`

`TAPE6_FLAGS` is a string of options, each of which can be one of the following:

* `F` is "Failures only". Only failed tests are shown in the report.
* `T` is "show Time". It controls if the time taken to run the test is shown in the report.
* `B` is "show Banner". It controls if the highly visible banner is shown in the report.
* `D` is "show Data". It controls if the data of a failed test is shown in the report.
* `O` is "fail Once". If a test fails, the testing is immediately stopped.
* `N` is "show assert Number". It controls if a assert number is shown in the report.
* `M` is "monochrome". It controls if colors can be used in console output.

If a flag is capitalized, the corresponding setting is enabled, otherwise it is disabled. The default is
no flags set.

Example:

```js
// show only failures
// stop at the first error
TAPE6_FLAGS=FO node tests/test-general.js
```

Browser tests read the string of flags from a query parameter called `flags`.

Example: `http://localhost:3000/?flags=FO`

Additional flags used by the web application:

* `S` id "show Stack". It used to show the stack of a failed test in the report. This setting can be
  changed in the UI of the web application. It is used to define the initial state of the flag.
* `C` is "show log". If it is set, the TAP reporter (see below) will duplicate the log of each test
  in the browser console.

## `TAPE6_PAR`

`TAPE6_PAR` is a number of parallel tests to run. The default is 0.

If this setting is not a positive number, [navigator.hardwareConcurrency](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/hardwareConcurrency) value is used.

This settings is used only by command-line test harness. It is ignored when running individual test files,
or in a browser.

Example:

```js
TAPE6_PAR=2 tape6
// the same as:
// tape6 --parallel 2
```

## `TAPE6_TAP`

This setting forces the use of [TAP](https://en.wikipedia.org/wiki/Test_Anything_Protocol) reporter.
Any non-empty string is accepted. The default is empty.

It is ignored by tests running in the browser.

Example:

```js
TAPE6_TAP=y node tests/test-general.js
```

## `TAPE6_JSONL`

This setting forces the use of [JSONL](https://jsonlines.org/) reporter. Any non-empty string is accepted. The default is empty.

It is ignored by tests running in the browser.

It is used mostly for postprocessing of test results. See `tape-six-proc`.

Example:

```js
TAPE6_JSONL=y node tests/test-general.js
```

## TTY and other reporters

If no `TAPE6_TAP` or `TAPE6_JSONL` is set, the TTY reporter is used by default.

Browser tests use a special web application to display the test results in the browser.

# Configuring tests

To determine what tests to run and how to access them the test harness uses the following algorithm:

1. In the current directory it tries to read `tape6.json` file.
2. If it is not present, it tries to read `tape6` section of `package.json` file.
3. Otherwise it is assume the default value described below.

When the configuration snippet is found, it is used to configure the test harness:

1. A type-related subsection is read. It can be one of the following: `node`, `deno`, `bun`, or `browser`
   depending on the type of the test harness. It is a list of test patterns.
2. A `tests` subsection is read. It is a list of test patterns. It is added to the list of patterns
   retrieved previously.
3. A browser reads the `importmap` section. It is used to configure the browser test harness.

`importmap` is the standard import map used in browser tests.
See [importmap](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap) for more details.

Example of `tape6.json` or the `tape6` section of `package.json`:

```json
{
  "tests": [
    "/tests/test-*.*js"
  ],
  "importmap": {
    "imports": {
      "tape-six": "../index.js",
      "tape-six/": "../src/"
    }
  }
}
```

The example above is taken from `package.json` of `tape-six`.

Example of `tape6` section of `package.json` with tests for different environments:

```json
{
  "tape6": {
    "node": ["/tests/node/test-*.js", "/node/tests/test-*.js"],
    "deno": ["/tests/deno/test-*.js", "/deno/tests/test-*.js"],
    "tests": ["/tests/test-*.js"],
  }
}
```
