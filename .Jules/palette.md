
## 2026-06-25 - Added Global Keyboard Focus Visible States
**Learning:** In Elementor setups, native focus rings are often stripped or insufficient, but blanket ':focus-visible' can conflict with complex form inputs (.elementor-field) that handle focus via box-shadow.
**Action:** Add global focus-visible styles but explicitly exclude .elementor-field using ':not()' to maintain design system integrity while vastly improving keyboard navigation accessibility.
