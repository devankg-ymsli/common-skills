---
name: pr-review-checklist
description: Use before a pull request is marked ready for review, or when the user asks to self-review a branch. Checks commit style, missing tests, and high-risk areas, then prepends a short risk summary to the PR description.
---

# PR Review Checklist

Run these steps against the current branch compared with its base (usually `origin/main`). Report findings; do not rewrite the author's code unless asked.

## 1. Collect the diff

1. Find the base: `git merge-base HEAD origin/main`.
2. List changed files: `git diff --name-status <base>...HEAD`.
3. List commits: `git log --format='%h %s' <base>..HEAD`.

## 2. Commit style

- Every subject must follow Conventional Commits: `type(scope): summary`, where type is one of `feat, fix, docs, refactor, test, chore, perf, build, ci, revert`.
- Subject is imperative, 72 characters or fewer, no trailing period.
- Flag `WIP`, `fixup!`, `squash!` and merge commits from the base branch. Suggest `git rebase -i --autosquash <base>` but never run it yourself.

## 3. Tests for changed functions

1. For each changed source file, list the functions or methods whose bodies changed (use the diff hunk headers and read the file where they are unclear).
2. Look for a matching test change: a test file for the same module (`foo.ts` -> `foo.test.ts`, `foo.spec.ts`, `__tests__/foo.ts`; `foo.py` -> `test_foo.py`; `Foo.java` -> `FooTest.java`) that references the function name.
3. List every changed function with no matching test change. Skip pure renames, formatting-only hunks, and generated files.

## 4. High-risk areas

Check each changed path against `references/risk-areas.md`. For every match, note the file and one line on why it matters. At minimum, always flag:

- database migrations and schema files
- authentication, authorisation, session and token handling
- public API surface: routes, OpenAPI specs, exported SDK types, event schemas

## 5. Risk summary

Prepend this block to the PR description (use `gh pr edit --body-file` if `gh` is available, otherwise print it for the user to paste). Keep it under 12 lines. Replace an existing block rather than adding a second one.

```
<!-- csp:risk-summary -->
**Risk:** Low | Medium | High
- Migrations: none | <files>
- Auth paths: none | <files>
- Public API: none | <files>
- Untested changes: none | <function (file)>, ...
- Commit style: OK | <n> commits need rewording
<!-- /csp:risk-summary -->
```

Risk is High if any migration or auth path is touched without tests, Medium if any public API or untested change is present, otherwise Low.

## 6. Finish

Tell the user what you found in three to six bullets. If the risk is High, recommend keeping the PR in draft until the gaps are fixed.
