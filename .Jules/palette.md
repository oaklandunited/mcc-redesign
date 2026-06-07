## 2024-05-24 - Elementor Form Field Focus Conflicts
**Learning:** Elementor fields (`.elementor-field`) in this theme implement custom focus styling via `box-shadow` and `border-color` that conflicts with generic global `outline` focus indicators, leading to double-focus rings.
**Action:** Always exclude `.elementor-field` when adding global `:focus-visible` styles to maintain the integrity of the design system's focus states.
