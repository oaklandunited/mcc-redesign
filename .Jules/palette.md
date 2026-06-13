## 2026-06-13 - Focus Visible Styles in Elementor
**Learning:** Elementor form fields handle their own focus styling via box-shadow and border-color, requiring exclusion from global :focus-visible rules to avoid clashing indicators.
**Action:** Exclude .elementor-field when applying global :focus-visible styles in Elementor-based themes.
