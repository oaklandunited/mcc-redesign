## 2026-06-30 - Elementor Form Field Focus Conflict
**Learning:** Elementor form fields (`.elementor-field`) handle their own focus styling via box-shadow and border-color, which conflicts with global `:focus-visible` rings.
**Action:** Exclude `.elementor-field` when applying global `:focus-visible` accessibility styles in Elementor themes using `:not(.elementor-field)`.
