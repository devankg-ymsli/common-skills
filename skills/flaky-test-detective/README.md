# Agent: Flaky Test Detective

A sub-agent that investigates tests which pass and fail without any code change, finds the cause, reproduces it, and proposes a fix.

## What it does

1. Reads the failing test, its fixtures and the code under test, and compares failing and passing runs.
2. Works through the usual causes in order: timing and async, shared state, order dependence, time and locale, randomness, external dependencies, resource limits.
3. Reproduces the failure, for example by running the test 50 times, shuffling test order with a fixed seed, or setting the CI timezone.
4. Proposes the smallest fix as a diff and explains why it works.

It does not add retries or skip the test to make the problem go away. It recommends quarantine only as a last resort, with a reason.

## When to use it

- A test fails in CI roughly one run in ten and passes on re-run.
- A test passes alone but fails in the full suite, or the other way round.
- A test started failing around midnight, at month end, or after a DST change.

## Compatibility

Works in Claude Code and Cursor. The agent uses Read, Grep, Glob and Bash. Bash is needed to run the test repeatedly and with different seeds; it only runs local test commands.

Have a failure log ready. A link to the CI job, or the pasted output, makes the investigation much faster.

## Example

Ask: "Use the flaky test detective on `OrderExportTest.exportsDailyReport`. It fails about once a day in CI. Log attached."

Typical report:

```
Root cause: the test builds "today's" report with LocalDate.now() but the
fixture inserts orders using UTC. CI runs in UTC; between 00:00 and 05:30 IST
the dates differ and the report is empty.

Reproduction: TZ=Asia/Kolkata with a fixed clock at 2026-12-14T01:00+05:30
fails 50/50 runs; passes 50/50 at 12:00.

Fix: inject a Clock into OrderExporter and use Clock.fixed(...) in the test
(diff below). Confidence: high.
```

## Tips

- Give it the test command your CI uses, including worker count and shard settings.
- If it finds a real bug in production code, treat that as a bug fix, not a test fix.

Owner: Meera Nair (QA)
