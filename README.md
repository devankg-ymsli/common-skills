# Common Skills

This repo is the source of truth for the Common Skills Platform: the internal catalogue of AI coding skills for Claude Code, Cursor, GitHub Copilot and Windsurf.

Most people never need to open this repo. Browse, install and rate skills on the site:

- Catalogue: <https://skills.example.internal> (placeholder)
- Submit a skill: <https://skills.example.internal/submit> (placeholder)
- CLI docs (`csp`): <https://skills.example.internal/docs/cli> (placeholder)

Use this repo if you want to submit or update a package with a pull request, or review one.

## Layout

```
common-skills/
  skills/
    <slug>/
      SKILL.md                         the instructions the AI loads
      README.md                        for humans
      csp.json                         practice, lifecycle, capability, tech (required)
      scripts/ references/ templates/  optional supporting files
  .github/
    CODEOWNERS
    PULL_REQUEST_TEMPLATE.md
    workflows/check.yml
  .gitleaks.toml
  CONTRIBUTING.md
```

Every skill lives in its own `skills/<slug>/` folder, so slugs are unique across the catalogue. `SKILL.md` holds the instructions the AI loads when the task matches; `README.md` explains the skill to a human deciding whether to install it.

## How a skill gets listed

1. **Pull request.** Either the site's Submit form opens one for you, or you open one directly. See [CONTRIBUTING.md](CONTRIBUTING.md).
2. **Automated checks.** `.github/workflows/check.yml` validates structure and metadata, scans for secrets with gitleaks, and makes sure the PR touches only one `skills/<slug>/` folder.
3. **AI CoE review.** A code owner reviews the diff on GitHub and approves or requests changes.
4. **Merge.** Squash or rebase onto `main`. Direct pushes to `main` are blocked.
5. **Live on the site.** A webhook syncs the merged package into the catalogue, tags the commit `<slug>@<version>`, and notifies the submitter. This usually takes under a minute.

Installs and downloads are served from the platform, not from GitHub, so nobody needs access to this repo to use a skill.

## Questions

Ask in the AI CoE Teams channel or open an issue in this repo.
