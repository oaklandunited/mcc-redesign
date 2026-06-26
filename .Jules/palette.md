## 2026-06-26 - Global Focus Visible State
**Learning:** In Elementor setups, global :focus-visible rules must explicitly exclude .elementor-field classes to avoid clashing with native form focus styles.
**Action:** Always append :not(.elementor-field) when adding global focus rings in Elementor projects.
