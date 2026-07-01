## 2024-07-01 - Elementor Form Field Focus Conflict
**Learning:** Elementor's `.elementor-field` components manage their own focus states via box-shadow and border-color, meaning global focus outlines can conflict and cause visual clutter.
**Action:** Exclude `.elementor-field` when applying global `:focus-visible` styles in Elementor-based WordPress themes.
