## 2024-06-04 - Elementor Focus State Conflicts
**Learning:** Elementor handles form field focus states internally (using custom `box-shadow` and `border-color` on `.elementor-field`), so applying a blanket `*:focus-visible` rule in an Elementor-based theme causes visual conflict (double-focus rings).
**Action:** Always exclude `.elementor-field` using `:not(.elementor-field)` when writing global `:focus-visible` accessibility utilities in Elementor environments.
