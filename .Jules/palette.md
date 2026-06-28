## 2024-06-28 - Elementor Focus Styles
**Learning:** In Elementor-based themes, form fields (`.elementor-field`) handle their own focus styling via box-shadow and border-color. Applying blanket global `:focus-visible` styles causes double-focus rings.
**Action:** Always exclude `.elementor-field` when applying global `:focus-visible` styles in this app.
