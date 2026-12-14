# Common Skills

This repo is the source of truth for the Common Skills Platform: the internal catalogue of AI coding skills, agents and MCP server configs for Claude Code, Cursor, GitHub Copilot and Windsurf.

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
      SKILL.md | AGENT.md | mcp.json   exactly one; decides the type
      README.md                        for humans
      csp.json                         catalogue metadata (required)
      scripts/ references/ templates/  optional supporting files
  .github/
    CODEOWNERS
    PULL_REQUEST_TEMPLATE.md
    workflows/check.yml
  .gitleaks.toml
  CONTRIBUTING.md
```

Every package lives in its own `skills/<slug>/` folder, so slugs are unique across skills, agents and MCP configs. The manifest file decides the type:

| Manifest   | Type  | What it is                                              |
|------------|-------|---------------------------------------------------------|
| `SKILL.md` | skill | Instructions the AI loads when the task matches         |
| `AGENT.md` | agent | A system prompt for a sub-agent with a focused job      |
| `mcp.json` | mcp   | An MCP server config with documented env variables      |

## How a skill gets listed

1. **Pull request.** Either the site's Submit form opens one for you, or you open one directly. See [CONTRIBUTING.md](CONTRIBUTING.md).
2. **Automated checks.** `.github/workflows/check.yml` validates structure and metadata, scans for secrets with gitleaks, and makes sure the PR touches only one `skills/<slug>/` folder.
3. **AI CoE review.** A code owner reviews the diff on GitHub and approves or requests changes.
4. **Merge.** Squash or rebase onto `main`. Direct pushes to `main` are blocked.
5. **Live on the site.** A webhook syncs the merged package into the catalogue, tags the commit `<slug>@<version>`, and notifies the submitter. This usually takes under a minute.

Installs and downloads are served from the platform, not from GitHub, so nobody needs access to this repo to use a skill.

## Questions

Ask in the AI CoE Teams channel or open an issue in this repo.
