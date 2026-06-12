## 2026-06-12 - Elementor Form Field Focus Constraints
**Learning:** Elementor form fields manage their own focus states via box-shadow and border-color, which conflict with generic global outline resets.
**Action:** Exclude .elementor-field when applying global :focus-visible rules in Elementor-heavy builds.
