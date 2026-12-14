---
name: adr-writer
description: Use when the user has made or is weighing an architectural decision and wants it recorded, or asks for an ADR. Writes an Architecture Decision Record in the team's template, numbered and filed alongside existing ADRs.
---

# ADR Writer

Write an Architecture Decision Record that someone joining the team in two years can read and understand: what was decided, why, and what it cost.

## 1. Find where ADRs live

1. Look for an existing ADR folder: `docs/adr/`, `docs/decisions/`, `adr/`, `architecture/decisions/`. Use the one that exists.
2. If none exists, propose `docs/adr/` and confirm with the user.
3. Read the two most recent ADRs to match tone, length and any local additions to the template.
4. Next number: the highest existing `NNNN-` prefix plus one, zero-padded to four digits.
5. File name: `NNNN-short-kebab-title.md`, for example `0012-use-postgres-for-job-queue.md`.

## 2. Gather the facts

You need these before writing. Ask for any that are missing, in a single short list of questions:

- The decision, in one sentence.
- The problem or force that made a decision necessary now.
- The options that were seriously considered (at least two, including "do nothing" where it is realistic).
- Why the chosen option won, and what made the others lose.
- Who decided, and the date.
- Constraints: budget, deadlines, team skills, compliance, existing contracts.

Do not invent options, benchmarks or numbers. If the user has not compared alternatives, say the ADR will be weak without them and offer to help list some.

## 3. Write it

Use `templates/adr.md` exactly: same headings, same order. Guidance per section:

- **Status**: `Proposed` unless the user says it is already agreed (`Accepted`). If it replaces an earlier ADR, write `Accepted, supersedes ADR-NNNN`.
- **Context**: facts and forces, neutral tone. No solution here.
- **Decision**: active voice, present tense: "We will use ...".
- **Options considered**: each option with honest pros and cons, not a strawman.
- **Consequences**: both the good and the bad. Include what becomes harder, new operational work, and what would make us revisit this decision.
- Keep it under two pages. Link to longer design docs rather than copying them.

## 4. Update links

- If it supersedes an ADR, change that ADR's status to `Superseded by ADR-NNNN` (the only edit allowed to an accepted ADR).
- If the folder has an index (`README.md` or `index.md`), add a row for the new ADR.

## 5. Hand over

Show the file path and the full ADR. Suggest that the user opens it as a PR so the decision gets reviewed, and that status moves to `Accepted` when it merges.
