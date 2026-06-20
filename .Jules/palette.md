## 2026-06-20 - Added Global Focus Visible
**Learning:** In the Mecoy child theme, Elementor form fields handle their own focus styling via box-shadow and border-color, which means global focus styles need to exclude them to avoid double-focus rings.
**Action:** Use `:focus-visible:not(.elementor-field)` to apply focus styles everywhere except on Elementor fields.
