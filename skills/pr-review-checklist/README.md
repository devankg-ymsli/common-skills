# PR Review Checklist

Runs the team's review standards on your branch before you mark a pull request ready, so reviewers spend their time on design rather than on missing tests and commit hygiene.

## What it does

1. Checks every commit on the branch against Conventional Commits.
2. Lists changed functions that have no matching test change.
3. Flags changes to database migrations, auth code and public APIs, using the patterns in `references/risk-areas.md`.
4. Prepends a short risk summary (Low / Medium / High) to the PR description.

It reports. It does not rewrite your code or your history.

## When to use it

- Just before you move a PR out of draft.
- When you pick up someone else's branch and want a quick read of what it touches.
- As a first pass before a human review on a large PR.

## Compatibility

Works in Claude Code and Cursor. For the PR description update, install and sign in to the GitHub CLI (`gh auth login`). Without `gh`, the skill prints the summary for you to paste.

To add risk patterns specific to your service, edit `references/risk-areas.md` in your local copy, or open a PR here so everyone gets them.

## Example

Ask: "Run the PR review checklist on this branch."

The skill adds this to the top of the PR description:

```
<!-- csp:risk-summary -->
**Risk:** Medium
- Migrations: none
- Auth paths: none
- Public API: api/openapi.yaml
- Untested changes: calculateDiscount (src/pricing/discount.ts)
- Commit style: 1 commit needs rewording
<!-- /csp:risk-summary -->
```

Then tells you which commit to reword and which function needs a test.

## Notes

- Re-running replaces the existing summary block instead of adding another.
- Generated files, lockfiles and formatting-only changes are ignored for the test check.

Owner: Himanshu Sharma (AI CoE)
