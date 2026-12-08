# M003 — Spatial Consistency

## Use when
Aligning layouts, grouping related fields, or resolving uneven spacing.

## Principles
1. **One scale:** use a defined scale such as 4, 8, 16, 24, 32, 48px.
2. **Group with space:** smaller gaps within a group, larger gaps between groups.
3. **Three working values:** tight 8px, default 16px, section 32px are useful conventions, not universal constraints.
4. **Padding follows type:** headings, body text, controls, cards, and sections follow coherent spacing rules.
5. **Check on the grid:** inspect alignment and rhythm across layouts and breakpoints.

## Implementation requirements
- Prefer spacing tokens instead of arbitrary per-element values.
- Align to a consistent layout grid while handling intentional optical adjustments.
- Keep semantic grouping perceptible in mobile, responsive, and zoomed modes.

## Audit checks
- Are sibling elements and repeated patterns spaced consistently?
- Is hierarchy communicated by proximity and section separation?
- Do spacing exceptions have a clear reason?
