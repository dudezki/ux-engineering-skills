# M002 — Adaptive UI Density

## Use when
Users work in data-heavy tables, grids, lists, or administrative dashboards.

## Principles
1. **Three tokens together:** coordinate row height, padding, and typography rather than shrinking one value in isolation.
2. **Three presets, not a slider:** Comfortable, Compact, Dense.
3. **Tables yes; forms no:** prioritize repetitive data presentation, maintaining accessible interaction targets for inputs and critical controls.
4. **Per user, per view:** persist preferences at the view level when appropriate, rather than imposing them on every page.
5. **Default from pointer:** coarse/touch pointers can default to Comfortable, fine pointers to Compact; capability detection is a hint, and explicit user choice wins.

## Illustrative tokens (adapt to application)

| Preset | Row height | Horizontal padding | Font size |
| --- | ---: | ---: | ---: |
| Comfortable | 52px | 16px | 15px |
| Compact | 40px | 12px | 14px |
| Dense | 32px | 8px | 13px |

## Implementation requirements
- Use centrally managed design tokens and an accessible three-option control.
- Preserve focus visibility, readability, wrapping, and minimum usable targets.
- Avoid clipping long content and test with zoom, localization, and hybrid-input devices.
- Respect explicit settings even if pointer capabilities change.
