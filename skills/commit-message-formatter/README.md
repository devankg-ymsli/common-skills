# Commit Message Formatter

Rewrites your unpushed commit messages into Conventional Commits, so the history is readable and release tooling can generate changelogs from it.

## What it does

- Finds commits on your branch that are not on the remote yet.
- Reads each commit's diff to choose the right type (`feat`, `fix`, `refactor`, ...) and scope.
- Proposes a new subject (and body where useful) for each commit and shows you a before/after table.
- After you confirm, rewords the commits without changing any code.
- Keeps trailers such as `Co-Authored-By` and `Signed-off-by`, and keeps Jira keys.

It never touches commits that are already pushed, and it never force-pushes.

## When to use it

- Before `git push`, when your local commits read like "wip", "fix stuff" or "address review".
- When CI or a reviewer rejects a PR for commit style.
- When you write a single commit and want the message formatted properly from the start.

## Compatibility

Claude Code only. No configuration needed. The skill uses the scopes already in your repo's recent history, so it fits in with existing conventions.

## Example

Ask: "Format my commits before I push."

```
Old subject                       Proposed subject
--------------------------------  ---------------------------------------------
wip                               feat(cart): add quantity limit per line item
fixed the test                    test(cart): cover quantity limit boundary
PAY-1423 Updated retry logic      fix(webhooks): back off between retries
                                  (Refs: PAY-1423 moved to footer)
```

Reply "go" to apply, or edit any line first.

## Notes

- If your working tree has uncommitted changes, the skill asks you to commit or stash them before rewording.
- If your branch is shared with others and already pushed, rewrite only with agreement from the people on it.

Owner: Devank G. (AI CoE)
