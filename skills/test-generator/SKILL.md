---
name: test-generator
description: Use when the user asks for unit tests for code they changed, or when a review found changed functions with no tests. Reads the diff, infers the repo's existing test style, and writes tests that run.
---

# Test Generator

Write unit tests for changed code. Match the repo that is in front of you; do not impose a house style it does not already use.

## 1. Find what changed

1. `git merge-base HEAD origin/main` for the base, then `git diff --name-status <base>...HEAD`.
2. If the branch has no diff against its base, ask which files or functions to cover instead of guessing.
3. For each changed source file, list the functions, methods or exported constants whose bodies changed. Use the diff hunk headers, then read the file where the hunk is ambiguous.
4. Skip pure renames, formatting-only hunks, generated files, lockfiles and vendored directories.

## 2. Infer the existing style

Before writing a line, establish all of the following. Read two or three existing test files near the code under test — not just one, and not only the newest.

| Question | Where to look |
|---|---|
| Which runner? | `vitest.config.*`, `jest.config.*`, `pytest.ini`, `pyproject.toml`, `pom.xml`, `go.mod`, the `test` script in `package.json` |
| Where do tests live? | Colocated `*.test.ts`, a `tests/` tree, `__tests__/`, `src/test/java/` |
| What naming? | `foo.test.ts` vs `foo.spec.ts`; `test_foo.py` vs `foo_test.py`; `FooTest.java` |
| Assertion style? | `expect().toBe()`, `assert`, `should`, `assertThat` |
| Fixtures and mocks? | Existing factories, builders, fakes — reuse them rather than inventing new ones |
| Setup conventions? | `beforeEach`, fixtures, test containers, in-memory DBs |

If the repo has no tests at all, say so, propose the runner that matches the stack, and ask before adding it as a dependency.

## 3. Write the tests

For each changed function, cover in this order:

1. **The happy path** the change was made for.
2. **Each distinct branch** in the changed code, including the early returns.
3. **Boundaries**: empty input, zero, one, the first value past a limit, the limit exactly.
4. **Error paths**: what should throw, reject or return an error result, and with what message.

Rules:

- One behaviour per test. The test name states the behaviour, not the function name: `returns an empty list when the cart has no items`, not `test getCart`.
- No assertions on incidental detail — do not pin a log line or a field the change did not touch.
- Prefer real values over mocks. Mock only what crosses a process boundary: network, clock, filesystem, randomness.
- Freeze time with the runner's own helper (`vi.setSystemTime`, `freezegun`, `Clock.fixed`) rather than sleeping.
- Keep each test readable top to bottom: arrange, act, assert, no shared mutable state between tests.

## 4. Do not bend the code to fit the test

If a function cannot be tested without changing it, stop and say which function and why. Adding an `export` so a pure helper can be imported is fine; report it. Anything larger — splitting a function, injecting a dependency, changing a signature — is a change the author should decide on, so propose it rather than doing it.

## 5. Run them

1. Run the suite with the repo's own command.
2. Iterate until the new tests pass. A test that does not run is not a test.
3. If a test fails because the **source** is wrong, do not edit the test to make it pass and do not edit the source to hide it. Report it: the function, the input, the expected and actual result.

## 6. Finish

Report in this shape:

- Files written, with the number of tests in each.
- The pass/fail output of the final run, quoted.
- Changed functions you did **not** cover, and why.
- Any suspected bug the tests surfaced, with the input that triggers it.
