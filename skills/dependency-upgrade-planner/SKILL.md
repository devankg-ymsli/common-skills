---
name: dependency-upgrade-planner
description: Use when dependencies are out of date, when a vulnerability scan needs acting on, or when the user asks how to safely upgrade a package or framework. Produces a staged plan ordered by risk, not a single bulk update.
---

# Dependency Upgrade Planner

Produce a plan someone can execute over several pull requests. Never run a bulk `update --latest` and hand back a broken lockfile.

## 1. Take stock

1. Identify the ecosystem from the manifest: `package.json`, `requirements.txt`/`pyproject.toml`, `pom.xml`/`build.gradle`, `go.mod`, `Gemfile`.
2. List what is outdated with the native tool — `npm outdated`, `pip list --outdated`, `mvn versions:display-dependency-updates`, `go list -m -u all`.
3. List known vulnerabilities — `npm audit`, `pip-audit`, `mvn dependency-check`, `govulncheck`.
4. Separate **direct** dependencies from **transitive** ones. A transitive CVE is usually fixed by bumping the direct parent, not by pinning the child.
5. Note the runtime floor: the Node, Python, JVM or Go version in CI and in the deployment image. An upgrade that needs a newer runtime is a runtime migration with a dependency bump attached, and must be planned as one.

## 2. Classify each upgrade

| Bucket | What goes in it | How to ship it |
|---|---|---|
| **Security — act now** | A CVE with a known exploit path *reachable from this code* | Its own PR, straight away |
| **Security — scheduled** | A CVE in a path this code does not reach, or a dev-only dependency | Batched into the next routine PR |
| **Patch** | `x.y.Z`, no API change | One batched PR for all of them |
| **Minor** | `x.Y.z`, additive | One PR per package, or small related batches |
| **Major** | `X.y.z`, breaking | One PR each, with the migration read first |
| **Blocked** | Needs a newer runtime, or a peer that has not released | Record the blocker and what unblocks it |

For a CVE, check reachability before you call it urgent: find the vulnerable symbol, then grep the codebase for a call path to it. "We depend on it" and "we call it" are different claims, and the plan must say which one is true.

## 3. For every major, read before you write

1. Find the release notes, changelog and migration guide for each version you are crossing. Crossing three majors means reading three.
2. List the breaking changes that actually touch this codebase: for each, the symbol, the files that use it, and the replacement.
3. Note any codemod the maintainer ships, and whether it covers the whole change or only part of it.
4. Check peer compatibility across the whole set before scheduling, so the plan does not strand you halfway.

## 4. Order the plan

Order by risk and by what unblocks what:

1. Reachable CVEs.
2. Patches, batched — cheap, and they clear noise from the next steps.
3. Runtime bump, if anything downstream needs it.
4. Build and test tooling, before the libraries that depend on it.
5. Majors, one at a time, leaf dependencies before the frameworks that wrap them.
6. Minors, batched by area.

Each step states: the packages and target versions, why it is at this position, the verification command, and the rollback.

## 5. Verification for each step

Name the concrete gate, not "run the tests":

- The suite command, and which suites matter for this package.
- The build, plus a type check where the language has one.
- A smoke path through the feature that actually uses the dependency.
- For anything touching auth, crypto, serialisation or the database driver: the specific manual check, because unit tests routinely miss behaviour changes there.
- `git revert` of the single PR as the rollback. This is the reason for one PR per major.

## 6. Finish

Output the plan as an ordered list of PR-sized steps. Then state what you could not determine — an unreachable changelog, an ambiguous CVE advisory, a peer range that has to be tested to be believed. Do not fill those gaps with a guess.

Do not apply the upgrades unless the user asks. The deliverable is the plan.
