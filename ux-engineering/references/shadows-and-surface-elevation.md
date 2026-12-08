# M008 — Shadows and Surface Elevation

## Use when

Cards, menus, or overlays need clearer separation from nearby surfaces, or similar components cast visibly different shadows.

## Method

1. Assign elevation by role. Start with flat or bordered surfaces for ordinary layout and reserve stronger elevation for floating menus, popovers, and dialogs. Reuse the design system's elevation tokens across components.
2. For a raised card, try two low-opacity layers. A small, close shadow defines the edge, and a wider, softer shadow provides depth. Use a subtle neutral tint that fits the surface palette.
3. Define elevation separately for dark themes. When a shadow disappears against a dark background, distinguish the raised surface with a small fill change or a subtle border. Use the same elevation roles across themes.
4. Verify on each real background. Check adjacent and stacked components, sharp edges, shadow clipping, and whether the interactive boundary stays clear when shadows are absent. Keep a distinct visible keyboard focus indicator.

## CSS starting point

```css
.card {
  box-shadow:
    0 1px 2px rgb(24 24 27 / 8%),
    0 8px 24px rgb(24 24 27 / 8%);
}
```

Tune the values against the actual surface, then store them in the appropriate theme token.
