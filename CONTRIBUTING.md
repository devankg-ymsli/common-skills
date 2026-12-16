# Contributing

Thanks for sharing something that works for you. This page covers how to submit a package, the format it must follow, and the rules reviewers apply.

## Two ways to submit

### 1. The site's Submit form (no git needed)

Go to <https://skills.example.internal/submit> (placeholder), fill in the form and drop a zip or folder. The site checks the package in your browser, scans it for secrets on the server, and then opens a pull request in this repo for you. You can follow it under **My skills**.

The form writes `csp.json` for you from the fields you fill in.

### 2. A direct pull request

1. Create a branch (or fork) from `main`.
2. Add or edit one folder under `skills/<slug>/`.
3. Run `csp validate` locally (see below).
4. Open a PR against `main` and complete the checklist in the template.

Attribution comes from the `owner` email in `csp.json`, not your GitHub login.

## Package format

Each package is a folder `skills/<slug>/`. The slug is lowercase kebab-case, 3 to 50 characters (`pr-review-checklist`, not `PR_Review`).

The folder contains:

- **A `SKILL.md` manifest.** YAML frontmatter with `name` (must equal the slug) and `description` (one or two sentences, written for the model, saying when to use it). The body is the instructions for the AI.

- **Optional supporting files** in `scripts/`, `references/` or `templates/`. Text only.

## Validate locally

```sh
npx -y @ymsli/csp@^0 validate skills/<slug>
# or check everything changed on your branch
npx -y @ymsli/csp@^0 validate --changed-since origin/main
```

`csp validate` runs the same checks as CI, apart from gitleaks.

## Rules

- **One skill per PR.** CI fails if a PR touches more than one `skills/<slug>/` folder or anything outside `skills/`.
- **Bump the version on every update.** Use semver: patch for wording fixes, minor for new behaviour, major for breaking changes to how the skill is used. Update `changelog` to match.
- **No secrets, ever.** No API keys, tokens, passwords, connection strings or real hostnames with credentials. Any secret pushed to this repo, even on a branch that is later deleted, is treated as compromised and must be rotated by its owner. Deleting the commit is not enough.
- **Licences.** `licence` must be `internal` or one of `MIT`, `Apache-2.0`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`. Do not vendor third-party code under any other licence.
- **No binaries.** Text files only, at most 500 files and 20 MB per package.

CI also warns (without failing) on risky patterns such as `curl ... | sh`, `rm -rf`, `eval`, unknown URLs and prompt-injection phrasing. Expect the reviewer to ask about them.

## Review

A member of `@ymsli/ai-coe` (or the folder's listed code owner) reviews every PR. New commits dismiss earlier approvals. Once merged, the package goes live on the site automatically.
