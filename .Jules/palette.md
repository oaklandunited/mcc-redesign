## 2024-10-24 - Global Focus Styles and Elementor Fields
**Learning:** Elementor form fields (`.elementor-field`) handle their own focus styling via `box-shadow` and `border-color`. Applying global `*:focus-visible` can conflict with these existing styles.
**Action:** Exclude `.elementor-field` using `:not(.elementor-field)` when applying global `:focus-visible` styles to ensure Elementor's native accessibility and design patterns are preserved.
