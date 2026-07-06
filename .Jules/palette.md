## 2026-07-06 - Global Focus Visible for Elementor
**Learning:** Elementor form fields (`.elementor-field`) handle their own focus styling via `box-shadow` and `border-color`. Applying a global `*:focus-visible` will cause conflicting and doubled focus rings on these specific fields.
**Action:** Always use `:not(.elementor-field)` when applying global focus-visible outlines in Elementor-based projects to respect component-level focus management.
