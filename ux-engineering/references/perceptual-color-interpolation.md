# M004 — Perceptual Color Interpolation

## Use when
Gradients, color transitions, or data visualizations have undesirable sRGB midpoints.

## Principles
1. Prefer perceptually informed interpolation when an sRGB gradient becomes muddy.
2. Inspect intermediary lightness, chroma, and hue rather than only endpoints.
3. Avoid unintended neutral/dull transitions; neutral transitions can be intentional.
4. Supply fallbacks and test feature support for target browsers.
5. Validate contrast, out-of-gamut handling, and brand color requirements.

## CSS pattern

```css
.gradient {
  background: linear-gradient(#2563eb, #facc15); /* fallback */
  background: linear-gradient(in oklch, #2563eb, #facc15);
}
```

## Caveats
- An OKLCH interpolation is not necessarily more suitable for every task: hue path, gamut mapping, and categorical data semantics matter.
- Validate actual output in supported browsers; do not assume visual consistency from syntax alone.
