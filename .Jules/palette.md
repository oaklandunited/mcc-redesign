## 2026-06-15 - Elementor Form Field Focus Styles
**Learning:** Elementor form fields in the Mecoy theme handle their own focus styling via `box-shadow` and `border-color`. Applying global `:focus-visible` outline styles directly to them creates conflicting/double outlines.
**Action:** Exclude `.elementor-field` when applying global `:focus-visible` keyboard accessibility styles.
