# 3rd-party property-based testing

Property-based testing generates many random inputs and checks an invariant holds for all of them. `tape-six` doesn't ship a generator — bring [`fast-check`](https://fast-check.dev/) (or another lib that throws on counterexample) and assert via `t.*`.

## fast-check

Install: `npm install --save-dev fast-check`. Throws plain `Error` (not `AssertionError`) on counterexample, with a message containing the failing seed and shrunk inputs.

### Passing property

```js
import * as fc from 'fast-check';
import test from 'tape-six';

test('string concat is associative', t => {
  fc.assert(
    fc.property(fc.string(), fc.string(), fc.string(), (a, b, c) => {
      return a + (b + c) === a + b + c;
    })
  );
  t.pass('property held over 100 random inputs');
});
```

`fc.assert` runs the property a configurable number of times (default 100) and returns silently on success. Add a `t.pass()` so the test contributes a counted assertion.

### Failing property — caught with t.throws

For negative-case tests where you _expect_ the property to fail (e.g. demonstrating a counterexample exists), wrap with `t.throws`:

```js
test('addition is not subtraction', t => {
  t.throws(
    () => fc.assert(fc.property(fc.integer(), fc.integer(), (a, b) => a + b === a - b)),
    err => err && /Property failed/.test(String(err.message)),
    'fast-check found a counterexample'
  );
});
```

### Failure rendering

A real test failure (the property is supposed to hold but doesn't) is recognized by tape-six (> 1.16.0) and rendered as a named `property` failure with the counterexample, seed, path, and shrink count as separate diagnostic fields — and the reported error (message, stack, `at:` location) is the **root cause** from inside your predicate, not fast-check's wrapper:

```
not ok 1 Property failed after 2 tests # time=5.290ms
  ---
  operator: property
  actual:   {"type":"Error","message":"boom at length 3", ...}
  counterexample: "[[0,0,0]]"
  seed: 42
  path: "1:1:1:1:3:4"
  shrunk: 5
  at: file:///.../my-test.mjs:6:30
  ...
```

The seed and path let you replay the exact failure with `fc.assert(prop, {seed: ..., path: ...})`. (Earlier tape-six versions render the raw message as `UNEXPECTED EXCEPTION`; the information is the same, just unparsed.)

### Tuning runs and seeds

```js
fc.assert(prop, {numRuns: 1000, seed: 42}); // deterministic, more iterations
```

Useful when a flaky property needs investigation, or when you want to lock down a known-good seed in CI.

## Race conditions with fc.scheduler

`fc.scheduler()` is an arbitrary that takes control of promise resolution order and explores interleavings — first-class race-condition testing with the same shrink-and-replay mechanics as plain properties. Wrap the async operations under test with `s.scheduleFunction(...)` (or `s.schedule(promise)`), then `await s.waitAll()`:

```js
import * as fc from 'fast-check';
import test from 'tape-six';

test('fc.scheduler finds the lost-update interleaving', async t => {
  await t.rejects(
    fc.assert(
      fc.asyncProperty(fc.scheduler(), async s => {
        const counter = {value: 0};
        const increment = s.scheduleFunction(async function increment() {
          const read = counter.value; // read...
          await Promise.resolve(); // ...yield to other tasks...
          counter.value = read + 1; // ...write
        });
        const runs = Promise.all([increment(), increment()]);
        await s.waitAll();
        await runs;
        return counter.value === 2;
      })
    ),
    /Property failed/,
    'the racy counter loses an update under some ordering'
  );
});
```

Here the property _should_ fail — the read-modify-write is not atomic, and the scheduler finds the ordering where both calls read `0` — so the demo asserts the rejection with `t.rejects`. In a real suite the property guards code that is supposed to be interleaving-safe, and a failure report carries the schedule that broke it plus the seed/path to replay it deterministically (`fc.schedulerFor` replays a specific ordering).

## Model-based testing

fast-check also tests stateful APIs against a simplified model: commands mutate the real system and the model together and check they agree; on failure the _command sequence_ shrinks to a minimal reproduction:

```js
class Counter {
  #value = 0;
  increment() {
    ++this.#value;
  }
  reset() {
    this.#value = 0;
  }
  get value() {
    return this.#value;
  }
}

const incrementCmd = {
  check: () => true,
  run(model, real) {
    real.increment();
    ++model.count;
    if (real.value !== model.count) throw new Error(`drift: ${real.value} != ${model.count}`);
  },
  toString: () => 'increment'
};
const resetCmd = {
  check: () => true,
  run(model, real) {
    real.reset();
    model.count = 0;
    if (real.value !== model.count) throw new Error(`drift: ${real.value} != ${model.count}`);
  },
  toString: () => 'reset'
};

test('Counter matches its model under command sequences', t => {
  fc.assert(
    fc.property(fc.commands([fc.constant(incrementCmd), fc.constant(resetCmd)]), cmds => {
      fc.modelRun(() => ({model: {count: 0}, real: new Counter()}), cmds);
    })
  );
  t.pass('all command sequences agree with the model');
});
```

`check(model)` gates when a command is applicable (always `true` here); `run(model, real)` applies it to both and asserts agreement. Use `fc.asyncModelRun` for async systems. Real command arbitraries usually carry generated arguments — e.g. `fc.nat().map(n => new AddCommand(n))` — rather than `fc.constant`.

## Browser tests

`fast-check` ships an ESM build. Add it to your importmap:

```jsonc
{
  "tape6": {
    "importmap": {
      "imports": {
        "fast-check": "/node_modules/fast-check/lib/esm/fast-check.js"
      }
    }
  }
}
```

Verify the path against `node_modules/fast-check/package.json#exports` for the version you installed.

## See also

- [Assertion libraries](./3rd‐party-assertion-libraries) — chai, node:assert, expect.
- [Mock libraries](./3rd‐party-mock-libraries) — node:test mock, sinon.
