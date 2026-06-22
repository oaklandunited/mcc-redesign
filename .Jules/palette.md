## 2026-06-22 - Global Focus Visible Styling
**Learning:** Elementor form fields manage their own focus states (via box-shadow/border-color), so global focus-visible styles must explicitly exclude `.elementor-field` to avoid conflicting focus rings.
**Action:** Applied `:focus-visible:not(.elementor-field)` to ensure accessible keyboard navigation without breaking form aesthetics.
