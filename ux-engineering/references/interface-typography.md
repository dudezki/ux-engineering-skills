# M010 — Interface Typography

## Use when

Choosing a product typeface, defining text styles, or diagnosing inconsistent typography between development and production.

## Method

1. **Choose the family deliberately.** Preserve the established brand typeface where one exists. When choosing a new family, compare candidates in actual screens with real copy, dense labels, and numerals. Check that the family suits the product and supports its languages and symbols.
2. **Start with one family and two weights.** Try regular (400) for body text and metadata and bold (700) for headings. Use size and line height to distinguish roles. For example, try 40px for a page title, 24px for a section heading, 18px for body text, and 14px for metadata. Adapt these starting values to the product's density and test at narrow widths and with zoom.
3. **Configure the font explicitly.** Serve the licensed font files and declare the weights and styles the UI uses. Use WOFF2 where supported, with a fallback stack and a font display strategy that keeps text readable while the font loads.
4. **Verify the deployed result.** In a clean browser profile, check that the intended font files load and the rendered font and weights match the design. Test slow or failed font loads for clipping, layout shifts, and unreadable labels.
