## 2026-05-31 - Elementor Focus Styles
**Learning:** In the Mecoy child theme, exclude `.elementor-field` when applying global `:focus-visible` styles, as Elementor form fields handle their own focus styling via `box-shadow` and `border-color`.
**Action:** Use `:focus-visible:not(.elementor-field)` to avoid focus outline conflicts on Elementor inputs.
