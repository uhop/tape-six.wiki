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

# Quick reference: Chai → tape-six

Chai's `expect`/`should`/`assert` styles all throw `AssertionError`, so they work inside `tape-six` tests as-is. You can also replace them with native `t.*` assertions:

| Chai                         | tape-six equivalent                  |
| ---------------------------- | ------------------------------------ |
| `expect(a).to.equal(b)`      | `t.equal(a, b)` or keep `expect`     |
| `expect(a).to.deep.equal(b)` | `t.deepEqual(a, b)` or keep `expect` |
| `expect(a).to.be.ok`         | `t.ok(a)` or keep `expect`           |
| `expect(fn).to.throw()`      | `t.throws(fn)` or keep `expect`      |
| `assert.equal(a, b)`         | `t.equal(a, b)` or keep `assert`     |
| `assert.deepEqual(a, b)`     | `t.deepEqual(a, b)` or keep `assert` |

You can mix both styles in the same test:

```js
import {describe, it} from 'tape-six';
import {expect} from 'chai';

describe('mixed assertions', () => {
  it('uses both', t => {
    expect(1).to.be.lessThan(2); // Chai — caught automatically
    t.equal(1 + 1, 2); // tape-six native
  });
});
```

# Notable differences

There are some differences between native `tape-six` assertions and assertions based on throwing errors. Here are the most notable ones:

- `tape-six` assertions can fail yet the test can continue. This allows collecting multiple failures and reporting them all at once.
  - Flag `O` (fail once) controls if a failed assertion terminates the test or not (see [supported flags](./Supported-flags)).
  - All exception-based assertions always terminate the test.
- `tape-six` assertions record successful tests, so we can see how many assertions were made in the test and how many of them were successful or failed. Exception-based assertions do not. Only failed assertions are recorded.
- In certain environments exception-based assertions are not effective. For example, if a test runs in an asynchronous callback, a thrown exception can be lost or misattributed.
  - This problem is generally bigger than that. Some environments have special facilities to track the asynchronous context, e.g., Node has [AsyncLocalStorage](https://nodejs.org/api/async_context.html#class-asynclocalstorage), yet browsers have nothing at the moment (as of 2/1/2026). There is an [AsyncContext](https://github.com/tc39/proposal-async-context) proposal for the Web, which is at Stage 2 right now.
