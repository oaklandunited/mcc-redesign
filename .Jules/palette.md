## 2024-05-30 - Elementor Form Field Focus Visibility
**Learning:** Elementor form fields (`.elementor-field`) handle their own focus styling via `box-shadow` and `border-color`. Applying a global `:focus-visible` outline creates a conflicting, doubled-up focus ring that looks broken.
**Action:** Always use `:focus-visible:not(.elementor-field)` when applying global focus styles in Elementor-based projects to ensure a clean, accessible focus state without overriding custom widget styles.
