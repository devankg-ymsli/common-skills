---
name: commit-message-formatter
description: Use when the user is about to push, asks to clean up commit messages, or writes a commit message that does not follow Conventional Commits. Rewrites unpushed commit messages into Conventional Commits format.
---

# Commit Message Formatter

Rewrite commit messages into Conventional Commits before they are pushed. Only touch commits that are not yet on the remote.

## 1. Find unpushed commits

1. Get the upstream: `git rev-parse --abbrev-ref --symbolic-full-name @{u}`. If there is none, use `origin/main`.
2. List commits: `git log --reverse --format='%H%x09%s' <upstream>..HEAD`.
3. If the list is empty, say so and stop. Never rewrite commits that already exist on the remote.

## 2. Format

```
<type>(<scope>): <summary>

<body>

<footer>
```

- **type**: `feat` (new behaviour), `fix` (bug fix), `docs`, `refactor` (no behaviour change), `perf`, `test`, `build`, `ci`, `chore`, `revert`. Pick by reading the diff (`git show --stat <sha>` and the hunks), not just the old message.
- **scope**: optional; the module or folder most affected, lowercase, one word (`api`, `auth`, `billing`). Reuse scopes that appear in recent history (`git log -50 --format=%s`).
- **summary**: imperative mood ("add", not "added" or "adds"), lowercase first letter, no trailing period, whole subject line 72 characters or fewer.
- **body**: optional; explain why, wrapped at 72 characters. Keep useful detail from the original message.
- **footer**: keep existing trailers exactly (`Co-Authored-By`, `Signed-off-by`, `Submitted-by`). Keep ticket keys such as `PAY-1423`; if the original had one in the subject, move it to a `Refs: PAY-1423` footer unless the repo's history keeps keys in the subject.
- **breaking changes**: add `!` after the type or scope and a `BREAKING CHANGE: <what consumers must do>` footer.

## 3. Show before you change anything

Print a table of old subject and proposed subject for each commit. Ask the user to confirm or edit. Do not rewrite until they confirm.

## 4. Rewrite

- One commit, HEAD only: `git commit --amend -m "<subject>" -m "<body>"`, keeping trailers.
- Several commits: stop if the working tree is dirty (ask the user to commit or stash first). Write the new messages, in commit order, to `$D/1.txt` ... `$D/N.txt` in a temp directory (`export D=$(mktemp -d)`), put `0` in `$D/n`, then reword without changing the base:
  `git rebase "$(git merge-base <upstream> HEAD)" --exec 'n=$(( $(cat "$D/n") + 1 )); echo $n > "$D/n"; git commit --amend -F "$D/$n.txt"'`
  If the rebase stops for any reason, run `git rebase --abort` and report what happened.
- Never use `--force` push. If the user pushes afterwards and the branch was already shared, warn them first.

## 5. Verify

Run `git log --format='%h %s' <upstream>..HEAD` and show the result. Confirm that the tree is unchanged: `git diff ORIG_HEAD HEAD --stat` should be empty after a pure reword.
