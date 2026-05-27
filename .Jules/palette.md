## 2024-05-24 - Focus Visible Styles and Elementor
**Learning:** In the Mecoy child theme, Elementor form fields (`.elementor-field`) handle their own focus styling via `box-shadow` and `border-color`. Applying a global `:focus-visible` outline creates conflicting, double-focus rings.
**Action:** Always exclude `.elementor-field` when applying global `:focus-visible` styles to Elementor-based themes.
