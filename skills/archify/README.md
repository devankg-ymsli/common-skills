# Archify

Describe a system in plain language — or paste a Mermaid diagram — and get back a standalone HTML file with an inline SVG diagram: architecture, sequence, data flow, or state machine. It opens in a browser with no build step and no server, and exports to PNG, SVG or WebM.

## When to reach for it

- You are writing an ADR or a design doc and need a diagram that is actually readable at review time.
- You have a Mermaid diagram that renders badly, or that you want in a deck.
- You need to show how a request moves through services, or how a record moves through a pipeline.
- You are documenting an existing system and want the diagram to follow the real code rather than your memory of it — point it at the repository and it reads the code for evidence.

It is not a drawing tool. You say what the system does; it decides the layout.

## What you get

A single `.html` file with the SVG inline, dark and light themes, and optional trace motion that animates a path through the diagram. Nothing is fetched at runtime, so it works offline and survives being emailed around.

For a diagram that has to go into PowerPoint, Word or Teams, use the companion `archify-office` skill — SVGs from here can lose their colours when Office re-renders them.

## Where it fits

Design stage, Shared Engineering. Useful to Backend, Web and SAP teams writing design documents or onboarding notes.

## Licence and attribution

MIT. Vendored from the upstream project by **tt-a1i** (v3.0), itself based on `Cocoon-AI/architecture-diagram-generator`. The upstream `LICENSE` is kept in this folder and must stay with the package.

This copy drops the upstream test suite — 202 files that only matter when developing the skill, not when running it. Everything else is unchanged. If you fix something here, send it upstream too, or the next version bump will overwrite you.
