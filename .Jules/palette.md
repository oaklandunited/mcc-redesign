## 2026-06-27 - Global Keyboard Focus Indicators
**Learning:** Elementor form fields handle their own focus styling, so a blanket global `:focus-visible` outline causes conflicting visual states on inputs.
**Action:** Always exclude `.elementor-field` when applying global `:focus-visible` rules in Elementor projects to ensure a clean, unified accessibility experience.
