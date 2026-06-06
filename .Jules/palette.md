## 2024-10-24 - Global Focus Visible Styles
**Learning:** Elementor form fields manage their own focus styles using box-shadow and border-color, which can conflict with global focus indicators.
**Action:** Use `:focus-visible:not(.elementor-field)` when applying global keyboard focus styles in Elementor-based themes.
