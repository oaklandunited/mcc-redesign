## 2024-05-15 - ARIA Current and Focus Visible for Custom Navigation
**Learning:** Visual active states (like `.is-active` on filter links) must be programmatically communicated to screen readers. Relying solely on CSS for keyboard focus leaves components inaccessible.
**Action:** Always pair visual active classes with `aria-current="page"` (or appropriate value) and ensure `.elementor-button` and custom interactive elements have explicitly defined `:focus-visible` styles with sufficient offset.
