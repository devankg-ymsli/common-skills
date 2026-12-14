# Agent: Test Generator

A sub-agent that reads your diff and drafts unit tests for the functions you changed, in the style your repo already uses.

## What it does

1. Lists the functions and methods that changed in the diff.
2. Reads nearby test files to learn the framework, file layout, mocking approach and naming.
3. Writes tests for the success path, each changed branch, boundary values and the error path.
4. Runs only the tests it touched and reports the result.

It never edits production code. If a test exposes what looks like a bug, it leaves that test marked as skipped or todo with a reason and tells you.

## When to use it

- You finished a change and want test coverage drafted before opening a PR.
- The PR Review Checklist skill flagged "untested changes".
- You are adding tests to an older module and want them to match the existing ones.

It is less useful for code with no existing tests anywhere in the repo, because it has no house style to copy. In that case tell it which framework to use.

## Compatibility

Claude Code only. The agent is installed under `.claude/agents/test-generator.md` and needs the Read, Grep, Glob, Bash, Edit and Write tools. Bash is used to run `git diff` and your test command.

## Example

Ask: "Use the test-generator agent on my current changes."

For a diff that changed `applyCoupon()` in `src/pricing/coupon.ts`, the agent might report:

```
Updated src/pricing/coupon.test.ts (Vitest, existing describe block)
applyCoupon:
  - applies a percentage coupon to the subtotal
  - caps the discount at maxDiscount
  - rejects an expired coupon with CouponExpiredError
  - returns the subtotal unchanged for a zero-value coupon
Ran: npx vitest run src/pricing/coupon.test.ts  (4 passed)
Skipped: formatCouponCode (rename only)
```

## Tips

- Review the generated tests as you would a colleague's. Check that the assertions test what the function should do, not just what it currently does.
- Point it at a specific diff or file range if the branch is large.

Owner: Ananya Iyer (AI CoE)
