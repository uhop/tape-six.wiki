<!-- markdownlint-disable-next-line first-line-heading -->

`test` is the entry point to the test suite:

```js
import test from 'tape-six';
// import {test} from 'tape-six';

// CommonJS:
// const {test} = require('tape-six');
// const {default: test} = require('tape-six');
```

# Signatures

This function registers a test suite. Available options:

- `async test(name, options, testFn)` &mdash; registers a test suite to be executed asynchronously.
  The returned promise is resolved when the test suite is finished.
  - In most cases no need to wait for the returned promise.
  - The test function has the following signature: `async testFn(tester)`
    - The test function can be async or sync. No need to return a promise.
- `test.skip(name, options, testFn)` &mdash; registers a test suite to be skipped.
  - It is used to mark a test suite to be skipped. It will not be executed.
- `test.todo(name, options, testFn)` &mdash; registers a test suite that is marked as work in progress.
  - Tests in this suite will be executed, errors will be reported but not counted as failures.
  - It is used to mark tests for incomplete features under development.
- `test.asPromise(name, options, testPromiseFn)` &mdash; registers a test suite to be executed asynchronously using the callback-style API to notify that the test suite is finished.
  - The test function has a different signature: `testPromiseFn(tester, resolve, reject)`.
    - The whole `resolve`/`reject` pair is modeled after the `Promise` API.
    - The `resolve` function is used to notify that the test suite is finished successfully.
      - The value passed to `resolve()` will be ignored.
    - The `reject` function is used to notify that the test suite is finished with an error.
      - The error passed to `reject()` will be reported as a failure.

# Arguments

The arguments mentioned above are:

- `name` &mdash; the optional name of the test suite. If not provided, it will be set to the name of the test function or `'(anonymous)'`.
- `options` &mdash; the optional options object. Available options:
  - `skip` &mdash; if `true`, the test suite will be skipped.
  - `todo` &mdash; if `true`, the test suite will be marked as work in progress.
  - `name` &mdash; the optional name of the test suite. If not provided, it will be set to the name of the test function or `'(anonymous)'`.
    - Can be overridden by the `name` argument.
  - `timeout` &mdash; the optional timeout in milliseconds. It is used for asynchronous tests.
    - If the timeout is exceeded, the test suite will be marked as failed.
    - **Important:** JavaScript does not provide a generic way to cancel asynchronous operations.
      When the timeout is exceeded, `tape6` will stop waiting for the test to finish,
      but it will continue running in the background.
    - The default: no timeout.
  - `testFn` &mdash; the optional test function to be executed (see below).
    - Can be overridden by the `testFn` argument.
  - `testPromiseFn` &mdash; the optional callback-based test function to be executed.
    - Can be overridden by the `testPromiseFn` argument.
- `testFn` &mdash; a test function to be executed. It will be called with the `tester` object.
  The result will be ignored.
  - This function can be synchronous or asynchronous.
- `testPromiseFn` &mdash; a callback-based test function to be executed (see below). It will be called with the `tester` object and two callbacks: `resolve` and `reject` modeled on the [Promise API](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise).
  - Value supplied to `resolve()` will be ignored.
  - Value supplied to `reject()` will be used as the error message.

# Examples

Given all that `test` and its helpers can be called like this:

```js
test(name, options, testFn);
test(name, testFn);
test(testFn);
test(name, options);
test(options, testFn);
test(options);

// examples:
test('foo', t => {
  t.pass();
});
test('bar', async t => {
  t.fail();
});
test(function baz(t) {
  t.ok(1 < 2);
});
test({
  name: 'qux',
  todo: true,
  testFn: t => {
    t.ok(1 < 2);
  }
});

test.skip('foo1', t => {
  t.pass();
  t.fail();
});

test.todo('foo2', t => {
  t.pass();
  t.fail();
});

test.asPromise('foo3', (t, resolve, reject) => {
  const stream = fs.readStream('foo.txt');

  let buffer = '';
  stream.on('data', chunk => {
    buffer += chunk;
  });
  stream.on('end', () => {
    t.equal(buffer, 'foo');
    resolve();
  });
  stream.on('error', error => reject(error));
});
```
