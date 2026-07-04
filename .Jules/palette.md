## 2026-07-04 - Global Focus Visible
**Learning:** Elementor fields handle their own focus styling via box-shadow and border-color, which conflicts with global outline resets.
**Action:** Exclude `.elementor-field` when applying global `:focus-visible` outline styles to maintain consistent form focus states.
