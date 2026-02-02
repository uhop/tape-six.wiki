# AssertionError

`tape-six` supports assertion libraries based on [AssertionError](https://nodejs.org/api/assert.html#class-assertassertionerror). Such libraries usually provide an elaborate way to construct an assertion and throw an `AssertionError` with a custom message and additional properties when the assertion fails.

`tape-six` can handle thrown errors in general (as failures) but provides special handling for `AssertionError` objects:

- Counts them as regular assertions
- Provides additional information similar to native `tape-six` assertions like stack trace, actual and expected values, etc.

Popular libraries based on `AssertionError` include:

- [node:assert](https://nodejs.org/api/assert.html) &mdash; provides `assert`-type functions
  - Supported by Node, Bun, Deno.
- [chai](https://www.chaijs.com/) &mdash; provides `expect` and `assert`-type functions
  - A generic implementation supported by all environments.
- more&hellip;

This support helps porting tests from other test frameworks to `tape-six`.

# Notable differences

There are some differences between native `tape-six` assertions and assertions based on throwing errors. Here are the most notable ones:

- `tape-six` assertions can fail yet the test can continue. It allows to collect multiple failures and report them all at once if needed.
  - Flag `failOnce` controls if a failed assertion terminates the test or not (see [supported flags](./Supported-flags)).
  - All exception-based assertions always terminate the test.
- `tape-six` assertions record successful tests, so we can see how many assertions were made in the test and how many of them were successful or failed. Exception-based assertions do not. Only failed assertions are recorded.
- In certain environments exception-based assertions are not effective. For example, if a test runs in an asynchronous callback, a thrown exception can be lost or misattributed.
  - This problem is generally bigger than that. Some environments have special facilities to track the asynchronous context, e.g., Node has [AsyncLocalStorage](https://nodejs.org/api/async_context.html#class-asynclocalstorage), yet browsers have nothing at the moment (as of 2/1/2026). There is an [AsyncContext](https://github.com/tc39/proposal-async-context) proposal for the Web, which is at Stage 2 right now.
