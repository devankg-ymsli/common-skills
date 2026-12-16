---
name: skill-author
description: Use when the user wants to write, scaffold or review a skill for the Common Skills catalogue, or asks why their submission failed review. Produces a package that passes the validator and a description that actually triggers.
---

# Skill Author

Help someone turn a repeatable task they already do into a skill others can install. The hard part is never the folder layout — it is the description and the scope.

## 1. Establish what the skill is

Ask for these before writing anything. Ask them in one short list, not one at a time.

1. **The task.** What do you do today, step by step, that you would rather hand over?
2. **The trigger.** What would someone be saying or doing when this should fire?
3. **The boundary.** What must it never do? What stays a human decision?
4. **The output.** What does the user have at the end — a file, a report, a PR comment?
5. **The team rule.** What does your team do differently from the general advice? This is usually the whole value of the skill.

If the answer to 5 is "nothing", say so: a skill that restates what the model already does well adds noise to the catalogue. Suggest a reference file or a shorter prompt instead.

## 2. Scaffold the package

```
skills/<slug>/
  SKILL.md       the instructions the AI loads
  README.md      for the human deciding whether to install it
  csp.json       catalogue metadata
  references/    optional: tables and lists the skill looks things up in
  templates/     optional: files the skill fills in
```

The slug is lowercase kebab-case, 3 to 50 characters, and must equal the `name` in the SKILL.md frontmatter.

## 3. Write the description — this is the part that matters

The `description` in the frontmatter is how the model decides to load the skill. It is written for the model, not for a person.

- Start with **when to use it**, in the words someone would actually use: "Use when the user asks for unit tests for code they changed, or when a review found changed functions with no tests."
- Name the trigger phrases and the situations. Include the ones people really say, not the formal name of the task.
- Then say what it does, in one clause.
- Keep it to one or two sentences. `csp.json` has a hard limit of 120 characters for its own description; the SKILL.md frontmatter can be longer.

Test it: read the description cold and ask whether you could tell this skill apart from the two nearest ones in the catalogue. If not, it will trigger on the wrong things or not at all.

## 4. Write the body

- Address the model directly. Imperative, numbered steps.
- Be specific where it matters: exact commands, exact file names, exact output format.
- State what **not** to do, and what to do when the situation does not fit — a step that says "if there is no diff, ask instead of guessing" prevents most bad runs.
- Put long lookup tables in `references/` and tell the skill when to read them. Keep SKILL.md to the procedure.
- End with a "finish" step saying exactly what to report back.

Length: as long as the procedure needs, no longer. Every line should change what the model does.

## 5. Write the README

Different audience: a person deciding whether to install this. Cover what it does, when to use it, compatibility, one concrete example with real output, and the limits. Name the owner at the end.

## 6. Fill in csp.json

```json
{
  "name": "Human Readable Name",
  "description": "One line, 10 to 120 characters.",
  "version": "1.0.0",
  "tools": ["claude-code", "cursor"],
  "category": "code-review",
  "owner": "you@yamaha-motor-india.com",
  "ownerName": "Your Name",
  "ownerTeam": "ai-coe",
  "licence": "internal",
  "changelog": "First release."
}
```

Only list a tool in `tools` if you have actually run the skill there.

## 7. Validate before opening the PR

```sh
npx -y @ymsli/csp@^0 validate skills/<slug>
```

Fix every error. Read each warning and either fix it or be ready to explain it in review — the risk lint flags piping a download into a shell, recursive deletes, dynamic evaluation and prompt-injection phrasing, and a reviewer will ask.

Then re-read the skill as a checklist: could someone follow it without asking you a question? Does any step depend on something only you have installed?

## 8. Finish

Report the files written, the validator output, and anything the author still needs to decide — usually the category, the tool list, or a boundary that is still vague.
