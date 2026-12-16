# Test Generator

Writes unit tests for the functions you just changed, in the style the repo already uses, and runs them until they pass.

## What it does

1. Reads the diff between your branch and its base, and lists the functions whose bodies changed.
2. Works out the runner, file naming, assertion style and fixture conventions from the tests already in the repo.
3. Writes tests covering the happy path, each branch, the boundaries and the error paths.
4. Runs the suite and iterates until the new tests are green.
5. Reports what it covered, what it skipped, and anything that looks like a real bug.

## When to use it

- After writing a feature, before opening the pull request.
- When the PR Review Checklist flags changed functions with no matching test change.
- When you inherit a module with thin coverage and want a sensible first suite.

## Compatibility

Works in all four tools. The skill reads your repo's own test config, so it adapts to Vitest, Jest, pytest, JUnit, Go's `testing` and similar. If the repo has no test runner at all, it proposes one and asks before adding a dependency.

## Example

Ask: "Write tests for what I changed on this branch."

```
src/pricing/discount.test.ts   7 tests
src/pricing/tiers.test.ts      4 tests

✓ 11 passed (11)

Not covered: renderBadge (src/ui/Badge.tsx) — JSX only, no logic.
Possible bug: applyDiscount(-5) returns a negative total rather than throwing.
```

## Notes

- It will not restructure your code to make it testable. If something is untestable, it tells you and suggests the change rather than making it.
- It will not weaken an assertion to get a green run. A failing test is reported as a finding.
- Generated files, lockfiles and formatting-only changes are ignored.

Owner: Priya Nair (QA team)
