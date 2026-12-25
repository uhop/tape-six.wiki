# 3rd-party mock libraries

`tape-six` doesn't ship a mocking library. The pattern is bring-your-own: install the lib you want,
use it to construct spies/stubs/fakes, and use tape-six's `t.*` assertions to inspect what the mock
recorded.

This works because mocks don't usually throw — they record state. Your test asserts on that state.

## When to use a fake

Prefer the real thing: a browser for browser code, a local server, a temporary directory, a short
real timeout, or a value passed in as an argument. A fake is often incomplete, and it can break code
that you didn't mean to test. When you must fake something, replace only that one function, and
restore it before the test ends.

## node:test mock (recommended)

Built into Node 20.4+ and available in Bun and Deno. Zero install, exposes `mock.fn`, `mock.method`,
`mock.timers`, and `mock.module`.

The `mock` namespace is independent of `node:test`'s test runner — you can pull just the mock helper
into a tape-six test:

```js
import {mock} from 'node:test';
import test from 'tape-six';

test('mock.fn — spy records calls', t => {
  const spy = mock.fn();
  spy(1, 2);
  spy('x');
  t.equal(spy.mock.calls.length, 2);
  t.deepEqual(spy.mock.calls[0].arguments, [1, 2]);
  t.deepEqual(spy.mock.calls[1].arguments, ['x']);
});

test('mock.fn — stub return values', t => {
  const greet = mock.fn(() => 'default');
  t.equal(greet(), 'default');
  greet.mock.mockImplementationOnce(() => 'override-once');
  t.equal(greet(), 'override-once');
  t.equal(greet(), 'default');
});

test('mock.method — replace a method on an object', t => {
  const obj = {add: (a, b) => a + b};
  const spy = mock.method(obj, 'add', () => 99);
  t.equal(obj.add(2, 3), 99);
  t.equal(spy.mock.calls.length, 1);
  spy.mock.restore();
  t.equal(obj.add(2, 3), 5);
});

test('mock.timers — control setTimeout', t => {
  mock.timers.enable({apis: ['setTimeout']});
  let fired = false;
  setTimeout(() => {
    fired = true;
  }, 1000);
  t.notOk(fired, 'not fired before tick');
  mock.timers.tick(1000);
  t.ok(fired, 'fired after tick');
  mock.timers.reset();
});
```

API reference: [Node mock docs](https://nodejs.org/api/test.html#class-mocktracker).

Browser caveat: `node:test` is not available in browsers. If you need spies in browser tests, use
sinon (below) with an importmap entry.

Cross-runtime: `mock.fn`, `mock.method`, and `mock.timers` work on Node, Bun, and Deno (checked
2026-11-09 on Node 26.13, Bun 1.4.4, and Deno 2.9.8). Earlier Bun and Deno releases lacked parts of
it. To run a mock-based test file on one runtime only, list it in that runtime's section — see
[Set up tests § Per-runtime sections](./Set-up-tests#per-runtime-sections).

### Fake timers and tape-six's own timers

`tape-six` holds the host's timer functions as they are when it loads. On Node and Bun, a test that
fakes `setTimeout` with `mock.timers` keeps its `timeout` working, and so does the runner's start
timer for the file. On Deno, `mock.timers` also stops timers held from before it was enabled,
`tape-six`'s included, so a test there can't time out while its timers are faked. Restore the timers
before the test ends, on every runtime:

```js
test.afterEach(() => mock.timers.reset());
```

## sinon

[`sinon`](https://sinonjs.org/) works the same way: build a spy/stub/fake, run code, assert with
`t.*` on `spy.callCount`, `spy.firstCall.args`, etc.

```js
import sinon from 'sinon';
import test from 'tape-six';

test('sinon spy', t => {
  const spy = sinon.spy();
  spy(1, 2);
  t.equal(spy.callCount, 1);
  t.deepEqual(spy.firstCall.args, [1, 2]);
});
```

For browser tests, add to `tape6.importmap`:

```jsonc
{
  "tape6": {
    "importmap": {
      "imports": {
        "sinon": "/node_modules/sinon/pkg/sinon-esm.js"
      }
    }
  }
}
```

The exact path depends on which sinon build you've installed; check
`node_modules/sinon/package.json#exports`.

## Notes on assertions

Both libraries record state on the spy/stub object — they don't throw on unexpected calls. Use `t.*`
to assert:

- Call counts → `t.equal(spy.mock.calls.length, n)` or `t.equal(spy.callCount, n)`.
- Arguments → `t.deepEqual(spy.mock.calls[i].arguments, [...])` or
  `t.deepEqual(spy.getCall(i).args, [...])`.
- Return values → `t.equal(spy.mock.calls[i].result, ...)` (node:test) or
  `t.equal(spy.returnValues[i], ...)` (sinon).

Anything that surfaces an error path (a stub that throws, a spy that wraps a real method that
throws) goes through tape-six's normal exception handling — see
[3rd-party assertion libraries](./3rd‐party-assertion-libraries).

## See also

- [Assertion libraries](./3rd‐party-assertion-libraries) — chai, node:assert, expect.
- [Property-based testing](./3rd‐party-property-based-testing) — fast-check.
