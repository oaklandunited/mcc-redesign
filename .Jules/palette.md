## 2026-02-02 - Exclude Elementor Fields from Global Focus Visible
**Learning:** In Elementor sites, applying a global :focus-visible outline conflicts with native form fields (.elementor-field) which handle their own focus states via box-shadow and border-color.
**Action:** Always explicitly exclude .elementor-field when adding global focus-visible enhancements to Elementor-based themes.
