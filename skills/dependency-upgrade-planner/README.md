# Dependency Upgrade Planner

Turns "47 packages are out of date and the scanner is shouting" into an ordered list of pull-request-sized steps, each with a reason, a verification gate and a rollback.

## What it does

1. Reads your manifest and lockfile, lists what is outdated and what has a known vulnerability.
2. Separates direct from transitive dependencies, so a transitive CVE gets fixed at the parent.
3. Checks whether a reported CVE is actually reachable from your code before calling it urgent.
4. For every major version, reads the migration guide and lists the breaking changes that touch your files.
5. Orders everything by risk and dependency, and writes the verification command and the rollback for each step.

## When to use it

- A vulnerability scan came back and you need to know what genuinely matters first.
- A framework major has been out for a while and the upgrade keeps getting deferred.
- You are planning a quarter's maintenance work and want it sized into real PRs.

## Compatibility

Works in Claude Code and Cursor. Supports npm/pnpm/yarn, pip/Poetry, Maven/Gradle and Go modules. Uses each ecosystem's own audit tool, so those need to be available locally.

## Example

Ask: "Plan the dependency upgrades for this service."

```
1. axios 1.6.2 → 1.7.9        reachable CVE (SSRF via redirect), own PR
2. 14 patch bumps             batched, no API change
3. Node 18 → 20               required by step 5, CI image + Dockerfile
4. vitest 1 → 2               tooling before libraries
5. express 4 → 5              major: 3 breaking changes touch 6 files
   verify: suite + smoke on /api/orders
   rollback: git revert of this PR

Blocked: @csp/sdk — awaiting a release compatible with express 5.
Could not determine: whether CVE-2024-xxxx is reachable; the advisory
does not name the symbol.
```

## Notes

- It produces a plan. It does not run the upgrades unless you ask it to.
- "We depend on it" and "we call it" are reported as different things, so you are not chasing unreachable CVEs.
- Upgrades needing a newer runtime are flagged as runtime migrations, not as ordinary bumps.

Owner: Arjun Mehta (Security team)
