# Design System

Builds and maintains the token layer underneath a UI: primitive tokens (raw colours, sizes), semantic tokens (`surface`, `danger`, `muted`) and component tokens, emitted as CSS variables with spacing and typography scales that actually hold together.

## When to reach for it

- You are starting a front end and want tokens in place before components calcify around hard-coded hex values.
- You have a codebase where `#C96442` appears in forty files and you want to pull it into one place.
- You need a component spec — states, variants, sizing — written down before three people implement the same button differently.
- Dark mode was bolted on and now some surfaces are unreadable.

## What it does not do

It does not pick your brand colours, and it will not make a bad palette work. Bring the palette; this decides how it is structured and applied.

## Where it fits

Design and Development stages, Web & OSS Engineering, and useful to Mobile where the same tokens drive a cross-platform theme.

Pairs with `accessibility-review`: tokens are where most contrast failures get fixed once instead of per-component.

## Licence and attribution

MIT, from **claudekit** (v1.0.0). Vendored unchanged. The upstream licence terms travel with the package — keep the attribution if you edit it.
