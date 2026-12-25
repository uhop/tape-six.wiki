<!-- markdownlint-disable-next-line first-line-heading -->

`Tester` provides assertions and an interface between a test suite and the test harness.

# Available properties

- `signal` &mdash; a signal
  ([AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal)) to cancel
  asynchronous operations.
  - It is triggered when the test is stopped or timed out.
  - It is useful to control potentially run-away asynchronous operations.

# Available methods

The following methods are available (all `msg` arguments are optional):

- Asserts:
  - `pass(msg)` &mdash; asserts that the test passed.
  - `fail(msg)` &mdash; asserts that the test failed.
  - `ok(val, msg)` &mdash; asserts that `val` is truthy.
    - `true()` &mdash; an alias of `ok()`.
    - `assert()` &mdash; an alias of `ok()`.
  - `notOk(val, msg)` &mdash; asserts that `val` is falsy.
    - `false()` &mdash; an alias of `notOk()`.
    - `notok()` &mdash; an alias of `notOk()`.
  - `error(err, msg)` &mdash; asserts that `err` is falsy.
    - `ifError()` &mdash; an alias of `error()`.
    - `ifErr()` &mdash; an alias of `error()`.
    - `iferror()` &mdash; an alias of `error()`.
  - `strictEqual(a, b, msg)` &mdash; asserts that `a` and `b` are strictly equal.
    - Strict equality is defined as `a === b`, except that `NaN` equals `NaN`.
    - `is()` &mdash; an alias of `strictEqual()`.
    - `equal()` &mdash; an alias of `strictEqual()`.
    - `isEqual()` &mdash; an alias of `strictEqual()`.
    - `equals()` &mdash; an alias of `strictEqual()`.
    - `strictEquals()` &mdash; an alias of `strictEqual()`.
  - `notStrictEqual(a, b, msg)` &mdash; asserts that `a` and `b` are not strictly equal.
    - `not()` &mdash; an alias of `notStrictEqual()`.
    - `notEqual()` &mdash; an alias of `notStrictEqual()`.
    - `notEquals()` &mdash; an alias of `notStrictEqual()`.
    - `notStrictEquals()` &mdash; an alias of `notStrictEqual()`.
    - `doesNotEqual()` &mdash; an alias of `notStrictEqual()`.
    - `isUnequal()` &mdash; an alias of `notStrictEqual()`.
    - `isNotEqual()` &mdash; an alias of `notStrictEqual()`.
    - `isNot()` &mdash; an alias of `notStrictEqual()`.
  - `looseEqual(a, b, msg)` &mdash; asserts that `a` and `b` are loosely equal.
    - Loose equality is defined as `a == b`.
    - `looseEquals()` &mdash; an alias of `looseEqual()`.
  - `notLooseEqual(a, b, msg)` &mdash; asserts that `a` and `b` are not loosely equal.
    - `notLooseEquals()` &mdash; an alias of `notLooseEqual()`.
  - `deepEqual(a, b, msg)` &mdash; asserts that `a` and `b` are deeply equal.
    - Individual components of `a` and `b` are compared recursively using the strict equality.
    - See [deep6's equal()](<https://github.com/uhop/deep6/wiki/equal()>) for details.
    - `same()` &mdash; an alias of `deepEqual()`.
    - `deepEquals()` &mdash; an alias of `deepEqual()`.
    - `isEquivalent()` &mdash; an alias of `deepEqual()`.
  - `notDeepEqual(a, b, msg)` &mdash; asserts that `a` and `b` are not deeply equal.
    - `notSame()` &mdash; an alias of `notDeepEqual()`.
    - `notDeepEquals()` &mdash; an alias of `notDeepEqual()`.
    - `notEquivalent()` &mdash; an alias of `notDeepEqual()`.
    - `notDeeply()` &mdash; an alias of `notDeepEqual()`.
    - `isNotDeepEqual()` &mdash; an alias of `notDeepEqual()`.
    - `isNotEquivalent()` &mdash; an alias of `notDeepEqual()`.
  - `deepLooseEqual(a, b, msg)` &mdash; asserts that `a` and `b` are deeply loosely equal.
    - Individual components of `a` and `b` are compared recursively using the loose equality.
  - `notDeepLooseEqual(a, b, msg)` &mdash; asserts that `a` and `b` are not deeply loosely equal.
  - `throws(fn, matcher, msg)` &mdash; asserts that `fn` throws. Returns the thrown value for
    further checks, or `undefined` when nothing was thrown.
    - `fn` is called with no arguments in the global context.
    - `matcher` is optional and checks the thrown value. See [Matchers](#matchers).
  - `doesNotThrow(fn, msg)` &mdash; asserts that `fn` does not throw.
  - `matchString(string, regexp, msg)` &mdash; asserts that `string` matches `regexp`.
  - `doesNotMatchString(string, regexp, msg)` &mdash; asserts that `string` does not match `regexp`.
  - `match(a, b, msg)` &mdash; asserts that `a` matches `b`.
    - A plain-object pattern doesn't match a class instance, such as an `Error`.
    - See [deep6's match()](<https://github.com/uhop/deep6/wiki/match()>) for details.
  - `doesNotMatch(a, b, msg)` &mdash; asserts that `a` does not match `b`.
  - `rejects(promise, matcher, msg)` &mdash; asserts that `promise` rejects. Resolves to the
    rejection reason for further checks, or `undefined` when the promise resolved.
    - This is an asynchronous method. It is likely to be waited for.
    - `matcher` is optional and checks the rejection reason, as in `throws()`.
    - `doesNotResolve()` &mdash; an alias of `rejects()`.
  - `resolves(promise, matcher, msg)` &mdash; asserts that `promise` resolves. Resolves to the
    resolved value for further checks, or `undefined` when the promise rejected.
    - This is an asynchronous method. It is likely to be waited for.
    - `matcher` is optional and checks the resolved value, as in `throws()`.
    - `doesNotReject()` &mdash; an alias of `resolves()`.
- Embedded test suites (all of them are asynchronous and should be waited for):
  - `test(name, options, testFn)` &mdash; runs a test suite asynchronously. See `test()` above.
  - `skip(name, options, testFn)` &mdash; skips a test suite asynchronously. See `test.skip()`
    above.
  - `todo(name, options, testFn)` &mdash; runs a provisional test suite asynchronously. See
    `test.todo()` above.
  - `asPromise(name, options, testPromiseFn)` &mdash; runs a test suite asynchronously. See
    `test.asPromise()` above.
  - Note: the top-level `test()` and its aliases (`describe()`, `it()`, `suite()`) auto-delegate to
    `t.test()` when called inside a test body. Using `t.test()` directly is preferred.
- Miscellaneous:
  - `any` &mdash; a symbol that can be used in deep equivalency asserts to match any value. See
    [deep6's any](https://github.com/uhop/deep6/wiki/any) for details.
    - `_` &mdash; an alias of `any`.
  - `plan(n)` &mdash; records the expected number of direct assertions. Emits a
    `# plan != count: expected N, ran M` TAP comment at test end if the count diverges (diagnostic
    only, doesn't fail the test). Subtest assertions don't count toward the parent's plan.
  - `comment(msg)` &mdash; sends a comment to the test harness. Rarely used.
  - `skipTest(...args, msg)` &mdash; stands in for one assertion: reports it as skipped and does
    nothing else. Rename an assertion to `skipTest` to skip it for now (`t.skipTest(a, b, 'msg')` in
    place of `t.equal(a, b, 'msg')`); the rest of the test still runs, and functions passed to it
    are not called.
  - `bailOut(msg)` &mdash; stops the test suite and sends a message to the test harness. The run is
    reported as failed and exits non-zero, even though no assertion failed.
- Evaluators:
  - `OK(condition, msg, options)` &mdash; a high-level helper for evaluating simple expressions. It
    takes a code snippet as a string and returns a code snippet as a string that checks the
    condition when evaluated with `eval()`.
    - _Available since 1.4.0._
    - Aliases: `TRUE()`, `ASSERT()`.
    - Arguments:
      - `condition` is a simple JavaScript expression (a code snippet) as a string.
      - `msg` is a string that describes the condition.
      - `options` is an object that can contain additional options. Right now the only supported
        option is `self` &mdash; a string that represents the name of the tester object. Default:
        `"t"`.
    - Return value: a code as a string that checks the condition when evaluated with `eval()`.
    - Supported signatures:
      - `OK(condition[, msg[, options]])`
      - `OK(condition, options)`
    - If `msg` is not provided, `condition` will be used.
    - If fails, it provides a dictionary of all top-level variables in the `condition` and their
      values helping to see what went wrong.
- Hooks (see [before and after hooks](./Before-and-after-hooks) for more information):
  - `beforeEach(fn)` &mdash; a function that is called before each test in the current scope.
  - `afterEach(fn)` &mdash; a function that is called after each test in the current scope.
  - `beforeAll(fn)` &mdash; a function that is called before all tests in the current scope.
  - `afterAll(fn)` &mdash; a function that is called after all tests in the current scope.
  - `before(fn)` &mdash; an alias for `beforeAll(fn)`.
  - `after(fn)` &mdash; an alias for `afterAll(fn)`.
  - Note: the top-level hook functions auto-delegate to the current tester when called inside a test
    body. Using `t.beforeAll()`, etc. is preferred.

In all cases, the `msg` message is optional. If it is not provided, some suitable generic message
will be used.

# Matchers

`throws()`, `rejects()`, and `resolves()` take an optional matcher before `msg`. It checks the
thrown value, the rejection reason, or the resolved value as is, since code can throw any value, not
only an `Error`. A matcher is one of the following:

- An `Error` class &mdash; matches its instances (`instanceof`).
- A regular expression &mdash; tested against the message of an `Error`, or against `String(value)`
  for any other value.
- Any other function &mdash; a predicate. A truthy result is a match.
- An object &mdash; a pattern for [deep6's match()](<https://github.com/uhop/deep6/wiki/match()>).
  Every key that the pattern names must be present in the value, and other keys are ignored.
- `null` or a primitive &mdash; compared with `===`. A string with no `msg` after it is the message.

A plain-object pattern doesn't match a class instance, such as an `Error`. To check a property of an
error, use a predicate, or check the value that the assertion returns:

```js
test('Check an error', async t => {
  t.throws(() => JSON.parse('{'), SyntaxError);
  t.throws(() => JSON.parse('{'), /JSON/);
  await t.rejects(readFile('no-such-file'), error => error.code === 'ENOENT');

  const error = await t.rejects(readFile('no-such-file'));
  t.equal(error?.code, 'ENOENT');
});
```

# Examples

```js
test('Sample test', async t => {
  const result = await getFromDb({first: 'Bob', last: 'Smith'});
  t.equal(result.position, 'chief bozo', 'the position is correct');
  t.ok(result.manager, 'the manager exists');

  const manager = await getFromDb(result.manager);
  t.ok(manager, 'the manager is retrieved');
  t.equal(manager.first, 'Jane', 'the manager is Jane');
  t.deepEqual(manager.employees, ['Bob Smith'], 'Jane manages only Bob Smith');
});
```

Examples on using `OK()` (AKA `TRUE()`, AKA `ASSERT()`):

```js
test('Use OK()', t => {
  const a = 1,
    b = 2,
    c = 'three';
  eval(t.OK('a + b + c === "3three"'));
  // when the condition fails we'll see:
  // actual: {"a":1,"b":2,"c":"three"}
  eval(t.OK('a + (b + c) === "12three"'));
});

test('Use ASSERT() with custom tester name', tester => {
  // in this example we use a custom tester name "tester" instead of the default "t"
  // it should be supplied as an option in the call (see below)
  const a = 1,
    b = 2,
    c = 'three';
  eval(tester.ASSERT('a + b + c === "3three"', {self: 'tester'}));

  // lets log the evaluated code to inspect it:
  console.log(tester.ASSERT('a + b + c === "3three"', {self: 'tester'}));
});
```
