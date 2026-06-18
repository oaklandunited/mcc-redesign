## 2026-06-18 - Added Global Focus Visible Styles
**Learning:** Global `:focus-visible` styles are crucial for keyboard navigation, but in Elementor/WordPress environments, form fields (`.elementor-field`) often have their own specific focus states (like box-shadow) that shouldn't be overridden.
**Action:** Always exclude builder-specific form classes (`.elementor-field`) when applying global focus outline resets.
