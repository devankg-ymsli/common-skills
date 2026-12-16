# Accessibility Review

Reviews the UI you changed against WCAG 2.2 AA and reports the barriers a real person would hit — each with who it blocks and the fix as a diff.

## What it does

1. Pulls the changed front-end files from your branch and reads each component in full.
2. Checks accessible names, keyboard operation, contrast, document structure, and the WCAG 2.2 additions (target size, focus not obscured, dragging alternatives, paste into password fields).
3. Computes contrast ratios from your actual design tokens and quotes the number.
4. Groups findings as Blocker, Serious or Minor, with a file, a line and a suggested fix.
5. Says plainly what static review cannot catch and still needs a manual pass.

## When to use it

- Before marking a front-end pull request ready for review.
- When building a new component you want to get right the first time.
- As a first sweep before an accessibility audit, so the easy findings are already gone.

## Compatibility

Works in Claude Code, Cursor and GitHub Copilot. Reads React, Vue, Svelte and plain HTML, plus the stylesheets they import. No browser or extra tooling needed — it is a code review, not a runtime scan.

## Example

Ask: "Accessibility review on this branch."

```
Blocker  src/components/IconButton.tsx:14
  Icon-only button with no accessible name.
  Blocks: screen reader and voice control users.
  Fix:   <button aria-label="Dismiss notification">

Serious  src/styles/tokens.css:22
  --text-muted #949494 on #ffffff is 2.9:1; AA needs 4.5:1.
  Fix:   darken to #6b6b6b (5.3:1)

Still needs a manual pass: keyboard-only run through checkout, NVDA on the modal.
```

## Notes

- It reports; it does not rewrite your components unless you ask.
- It will not claim a page is "WCAG compliant". Static review cannot establish that, and the report says so.
- Contrast findings quote the token pair and the computed ratio, so you can check the arithmetic.

Owner: Rahul Verma (Platform team)
