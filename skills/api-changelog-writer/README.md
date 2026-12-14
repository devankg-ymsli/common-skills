# API Changelog Writer

Compares two versions of an OpenAPI spec and drafts a changelog for the teams that call your API, with breaking changes first and a concrete action for each one.

## What it does

- Picks the spec at your last release tag and the current one (or any two you name).
- Diffs them with `oasdiff` if installed, or by walking the documents itself.
- Sorts every change into Breaking, Added, Deprecated or Changed, using explicit rules (for example, a new required request field is breaking; a new optional one is not).
- Writes the changelog in plain language, with before/after JSON for breaking shape changes.
- Warns you if `info.version` does not reflect the size of the change.

## When to use it

- Before releasing a new API version.
- When a PR changes `openapi.yaml` and the reviewer asks "is this breaking?".
- When consumers ask what changed between two versions you already shipped.

## Compatibility

Works in Claude Code and GitHub Copilot. Optional but recommended: install `oasdiff` for a more precise diff (`brew install oasdiff`, or a release binary from the oasdiff GitHub project). Without it the skill still works, but double-check the breaking list on large specs.

## Example

Ask: "Write the API changelog for orders-api since the last release."

```
## 3.0.0 - 2026-12-14

### Breaking changes
- `POST /orders`: `deliverySlotId` is now required. **Action:** send a slot id
  from `GET /delivery-slots` with every new order.
- `GET /orders/{id}`: `customerName` removed from the response. **Action:** read
  `customer.displayName` instead.

### Added
- `GET /orders/{id}/events`: returns the order's status history.

### Deprecated
- `GET /orders/search`: use `GET /orders?query=` instead. Removal date to be announced.
```

## Notes

- It leaves out internal details such as ticket numbers and class names.
- It never invents removal dates for deprecations. Give it one if you have one.

Owner: Rahul Verma (Platform)
