## 2026-05-28 - Global Focus Styles with Elementor
**Learning:** When applying global `:focus-visible` styles for better keyboard accessibility in an Elementor-based theme, it's necessary to exclude Elementor form fields (`.elementor-field`).
**Action:** Use `:focus-visible:not(.elementor-field)` to apply global focus outlines, as Elementor form fields already have their own focus styling via `box-shadow` and `border-color`.
