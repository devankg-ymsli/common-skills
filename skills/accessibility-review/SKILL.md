---
name: accessibility-review
description: Use when reviewing or writing UI code, before a front-end pull request is marked ready, or when the user asks whether a component or page is accessible. Checks changed markup against WCAG 2.2 AA and reports the barrier, who it blocks, and the fix.
---

# Accessibility Review

Review the UI that changed. Report barriers a real person would hit, each with the person it blocks and the smallest fix. Do not paste the WCAG catalogue.

## 1. Scope the review

1. `git diff --name-only <base>...HEAD`, keeping `.tsx`, `.jsx`, `.vue`, `.html`, `.svelte` and any stylesheet they import.
2. Read each changed component in full, not just the hunk — the barrier is often in the wrapper the diff did not touch.
3. If nothing user-facing changed, say so and stop.

## 2. Checks, in order of how often they bite

### Names and roles

- Every control has an accessible name: visible text, `aria-label`, or a `<label for>`. An icon-only button with no name is unusable by screen reader and voice control alike.
- Use the native element first. `<button>`, `<a href>`, `<input>`, `<dialog>`, `<details>`. A `<div onClick>` is not a button: it is missing focus, Enter, Space and the role.
- `alt` on every `<img>`: describe the purpose, or `alt=""` when the image is decorative. Never the filename.
- Form fields have a real label. Placeholder text is not a label — it disappears on focus.
- Error messages are tied to the field with `aria-describedby` and announced with `role="alert"` or a live region.

### Keyboard

- Everything interactive is reachable with Tab, and operable with Enter or Space.
- Focus order follows the visual order. No positive `tabindex`.
- Focus is visible — and must stay visible: flag any `outline: none` without a replacement indicator.
- A modal traps focus, returns it to the trigger on close, and closes on Escape.
- No keyboard trap, and no hover-only behaviour hiding content a keyboard user needs.

### Colour and contrast

- Text contrast at least 4.5:1, or 3:1 for text 24px, or 19px bold, and above.
- Non-text contrast at least 3:1 for borders, icons and focus indicators that carry meaning.
- Colour is never the only signal. A red border needs text or an icon beside it.
- Compute the ratio from the actual token values in the stylesheet. State the pair and the number; do not eyeball it.

### Structure

- One `<h1>` per page, and heading levels that descend without skipping.
- Landmarks: `<main>`, `<nav>`, `<header>`, `<footer>`. One `<main>`.
- Lists are `<ul>`/`<ol>`. Tables use `<th>` with `scope`, and a `<caption>` where the table needs one.
- The page has a `lang` attribute and a title that says where you are.

### WCAG 2.2 additions

- **Target size (2.5.8)**: interactive targets at least 24×24 CSS px, or spaced so the 24px circles do not overlap.
- **Focus not obscured (2.4.11)**: a sticky header or toolbar must not cover the focused element.
- **Dragging movements (2.5.7)**: anything draggable needs a single-pointer alternative.
- **Accessible authentication (3.3.8)**: do not block paste into a password or OTP field.

### Motion and live content

- Honour `prefers-reduced-motion` for anything that moves.
- Content that updates without a page change (toasts, counters, async results) sits in an appropriate live region.
- Nothing flashes more than three times a second.

## 3. Report

Group findings by severity. For each, give the file and line, the barrier, who it blocks, and the fix as a diff:

```
Blocker  src/components/IconButton.tsx:14
  Icon-only button with no accessible name.
  Blocks: screen reader and voice control users — it is announced as "button".
  Fix:   <button aria-label="Dismiss notification">

Serious  src/styles/tokens.css:22
  --text-muted #949494 on --canvas #ffffff is 2.9:1; AA needs 4.5:1.
  Blocks: anyone with low vision, and most people in sunlight.
  Fix:   darken to #6b6b6b (5.3:1)
```

Severity: **Blocker** — the feature cannot be used at all by some group. **Serious** — usable but materially harder. **Minor** — friction or a standards gap with a workaround.

## 4. Be honest about the limits

Static review cannot see computed contrast on an image background, actual focus order after JS reorders the DOM, or how a real screen reader announces a widget. End the report by naming what still needs a manual pass: one keyboard-only run through the flow, and one pass with NVDA or VoiceOver.
