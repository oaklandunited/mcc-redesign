## 2024-07-03 - Global Focus Visible Styling
**Learning:** In Elementor-based themes, global `:focus-visible` styles can conflict with Elementor's native form fields, which handle their own focus styling via `box-shadow` and `border-color`.
**Action:** Always use `:focus-visible:not(.elementor-field)` when implementing global focus rings in Elementor child themes to prevent double-focus rings and maintain design system consistency.
