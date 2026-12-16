# Skill Author

Helps you turn something you already do by hand into a skill the rest of us can install — and gets the description right, which is the part that decides whether it ever fires.

## What it does

1. Asks the five questions that define a skill: the task, the trigger, the boundary, the output, and the team rule that makes it worth sharing.
2. Scaffolds `SKILL.md`, `README.md` and `csp.json` in the catalogue's layout.
3. Writes a description aimed at the model, built around when to use it, and checks it is distinguishable from the nearest skills already listed.
4. Writes the README for the human who has to decide whether to install it.
5. Runs `csp validate` and walks you through the errors and risk warnings before you open the PR.

## When to use it

- You keep pasting the same prompt and want it to live somewhere shared.
- Your submission failed CI or review and you want to know why.
- You want to review someone else's draft skill before approving it.

## Compatibility

Works in all four tools. Validation uses the `csp` CLI via `npx`, which needs network access the first time.

## Example

Ask: "Help me turn our release checklist into a skill."

The skill asks what triggers it and what must stay a human decision, then writes:

```
skills/release-checklist/
  SKILL.md    frontmatter + 6 numbered steps
  README.md   what it does, limits, example output
  csp.json    v1.0.0, category git-workflow

✓ validate: no errors
! risk lint: step 4 suggests `rm -rf dist/` — expect a reviewer to ask

Still to decide: should it ever push a tag, or only print the command?
```

## Notes

- If your idea is something the model already does well without extra instructions, it will tell you so rather than help you add noise to the catalogue.
- It will not invent your team's conventions. Where it needs a rule it does not know, it asks.
- `tools` should only list what you have actually tested; the skill will push back if you list all four by default.

Owner: Devank G. (AI CoE)
