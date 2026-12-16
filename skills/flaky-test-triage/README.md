# Flaky Test Triage

Turns "just rerun it" into an answer. Reproduces an intermittent failure, names the cause, and either fixes it or quarantines it with an owner and an expiry date.

## What it does

1. Confirms the test really is flaky by running it on the failing commit — 20 times alone, 20 times in the full suite.
2. Classifies the cause: clock, test pollution, parallelism, network, unordered results, randomness or a timing assumption.
3. Forces the cause to prove the theory rather than guessing from the stack trace.
4. Proposes the smallest fix, then re-runs to show the failure rate is zero.
5. Where a fix is out of scope, writes a time-boxed quarantine block naming the owner and the ticket.

## When to use it

- CI went red, you hit rerun, and it went green.
- A test fails only on the build server, or only on a Monday.
- You are about to add `--retries` to the test command and would rather not.

## Compatibility

Works in Claude Code and Cursor. Needs to be able to run your test suite locally. Repeat runs use `pytest-repeat` for pytest; Vitest and Jest need no extra plugin.

## Example

Ask: "This checkout test keeps failing on CI, sort it out."

```
checkout › applies the weekend surcharge
  isolated   0/20 failures
  in-suite   3/20 failures
  Cause      test pollution — cart fixture is module-level and
             mutated by 'adds a second item' when it runs first
  Fix        build the cart in beforeEach
  After fix  0/20 isolated, 0/20 in-suite
```

## Notes

- It will not delete a flaky test, and it will not add blanket retries to the suite.
- A test that fails on every run of a commit is a regression, not a flake — the skill says so and stops.
- Quarantines always carry an owner, a ticket and an expiry, so they surface again instead of rotting.

Owner: Priya Nair (QA team)
