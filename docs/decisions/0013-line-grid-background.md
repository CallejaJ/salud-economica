# 0013. Line grid background

- **Date**: 2026-12-23
- **Status**: Accepted

## Context

The shared standard (`CallejaJ/project-standard`, decision 0002) replaced the dot grid behind every page with a fine line grid that fades in and out while scrolling. Salud Económica still drew the old dots.

## Decision

Follow the standard: `body` draws a 32 px grid of 1 px lines in `--grid-line`, which replaces `--grid-dot`, and `body::before` lays three soft radial patches of `--bg` over it, fixed to the viewport. The Open Graph source `tools/prompts/og.html` uses the same grid and `public/og.png` is rendered again.

## Alternatives

| Option | Why not |
|---|---|
| **Keep the dot grid** | Drifts from the shared standard |
| **Static grid without the fade** | The standard asks for the fade; it costs no JavaScript |

## Consequences

- `body` is a stacking context (`isolation: isolate`); nothing in the app uses a negative `z-index`, so no layer moves
- The grid is lighter than the dots, which keeps the background quieter behind the verdict for readers with dyscalculia
