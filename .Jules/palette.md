## 2024-05-24 - Active Filter State Accessibility
**Learning:** Visual active classes (like `.is-active` or `border-bottom` highlights) on filter navigation links must be paired with `aria-current="page"` to ensure screen reader users are aware of the currently applied filter context.
**Action:** When adding or maintaining taxonomy or category filter links in WordPress templates (e.g., using `get_term_link`), ensure that the conditional logic that applies the visual active class also injects `aria-current="page"`.
