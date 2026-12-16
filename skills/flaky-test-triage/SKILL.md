---
name: flaky-test-triage
description: Use when a test fails intermittently, when CI is red on a rerun-and-it-passes test, or when the user asks which tests are flaky. Reproduces the failure, classifies the cause, and proposes a fix or a time-boxed quarantine.
---

# Flaky Test Triage

A flaky test is one that passes and fails on the same commit. Treat it as a bug in the test or in the code under test — never as noise to be rerun away.

## 1. Confirm it is actually flaky

1. Get the failing test's name and the commit it failed on.
2. Check out that exact commit. A test that fails on a newer commit is a regression, not a flake — say so and stop.
3. Run the single test in isolation 20 times:
   - Vitest / Jest: `--reporter=dot -t '<name>' --retry=0`, in a loop.
   - pytest: `pytest -k '<name>' --count=20` (needs `pytest-repeat`).
4. Then run it 20 times **with the full suite**, since many flakes only appear under shared state or parallelism.
5. Record the failure rate for each. Isolated-pass plus suite-fail points straight at test pollution.

## 2. Classify the cause

Work down this list and stop at the first that matches the evidence.

| Cause | What you will see | Typical fix |
|---|---|---|
| **Time** | Fails near midnight, month end, or on a DST boundary; uses `now()` | Freeze the clock; never assert on a live timestamp |
| **Order / shared state** | Passes alone, fails in the suite; passes when the suite is reordered | Reset the fixture in `beforeEach`; stop reusing a module-level object |
| **Concurrency** | Fails only with workers > 1; two tests touch the same file, port, table or temp dir | Give each worker its own resource; do not serialise the whole suite to hide it |
| **Network / external** | Fails on a timeout; calls a real host | Stub at the boundary; a retry around a real call is not a fix |
| **Unordered collection** | Asserts on array or map order from a set, a `Promise.all`, or a SQL query without `ORDER BY` | Sort before asserting, or assert on membership |
| **Randomness** | Uses a random id, a faker value, a UUID | Seed it, and print the seed on failure |
| **Timing / sleep** | Uses `sleep`, a fixed `waitFor` timeout, or an animation | Wait for the condition, not a duration |

Reproduce once more after you have a theory, with the cause forced — skew the clock, pin the worker count, reorder the suite. A theory you cannot trigger on demand is a guess; label it as one.

## 3. Fix it, or quarantine it

Prefer a fix. Propose the smallest change that removes the nondeterminism, and re-run 20× isolated and 20× in-suite to show the failure rate is now zero.

Quarantine only when the fix is not yours to make or is genuinely larger than the triage. It is time-boxed and always has an owner and a ticket:

```
// csp:quarantine owner=<email> ticket=<KEY-123> until=<YYYY-MM-DD>
// Flaky: fails ~3/20 under parallel workers, shared temp dir. See ticket.
```

Then skip it with the runner's own mechanism (`it.skip`, `@pytest.mark.skip(reason=...)`, `t.Skip()`). Never delete a flaky test, and never add a blanket `--retries` to the suite to make the red go away — that hides the next real failure too.

## 4. Finish

Report, per test:

- Failure rate isolated and in-suite, as `n/20`.
- The classified cause and the evidence for it.
- The fix applied, or the quarantine block with its ticket and expiry.
- Anything you could not reproduce — say so plainly rather than guessing.
