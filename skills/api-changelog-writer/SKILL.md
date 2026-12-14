---
name: api-changelog-writer
description: Use when an OpenAPI spec changed and the user needs release notes or a changelog for API consumers. Compares two versions of the spec and drafts a consumer-facing changelog that leads with breaking changes.
---

# API Changelog Writer

Draft a changelog for people who call the API, not for the team that built it. They care about what they must change and what they can now do.

## 1. Get the two specs

- Default: the spec at the last release tag versus the working tree. Find the tag with `git describe --tags --abbrev=0`, then `git show <tag>:<path/to/openapi.yaml> > /tmp/old.yaml`.
- If the user names two files, refs or URLs, use those.
- If several spec files exist, ask which API this changelog is for.

## 2. Diff the specs

If `oasdiff` is available, run `oasdiff changelog old.yaml new.yaml --format json` and `oasdiff breaking old.yaml new.yaml`. Otherwise compare the documents yourself, path by path and schema by schema, resolving `$ref`s.

## 3. Classify every change

**Breaking** (consumers must act):
- endpoint or method removed; path or path parameter renamed
- request field added as required; optional field made required
- response field removed or renamed, or its type changed
- enum value removed from a response, or added to a request field that clients validate strictly
- tighter validation: lower `maxLength`, new `pattern`, narrower range
- auth scheme or required scope changed; success status code changed

**Added**: new endpoints, new optional request fields, new response fields, new enum values in requests.

**Deprecated**: anything newly marked `deprecated: true`. Include the replacement and a removal date if the spec or the user gives one. Never invent a date.

**Changed**: behaviour visible to consumers that is not breaking, such as a looser limit or a new default.

Ignore description wording, examples, `operationId` renames and reordering unless they change behaviour.

## 4. Write the changelog

```
## <version> - <YYYY-MM-DD>

### Breaking changes
- `<METHOD> <path>`: <what changed>. **Action:** <what the consumer must do>.

### Added
### Deprecated
### Changed
```

- Lead each bullet with the endpoint or schema in code formatting.
- Every breaking item gets an **Action** line with a concrete migration step, plus a short before/after JSON snippet if the shape changed.
- Leave out empty sections. If there are no breaking changes, say so in one line at the top.
- Plain language. No internal ticket numbers, class names or team names.

## 5. Check before handing over

Re-read each breaking item against the diff. If the spec's `info.version` was not bumped, or was bumped only as a patch while there are breaking changes, tell the user. Show the draft and ask where to save it (default: prepend to `CHANGELOG.md` next to the spec).
