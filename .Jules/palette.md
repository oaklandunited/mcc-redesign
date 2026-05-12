## 2024-05-12 - ARIA Current State on Filter Navigations
**Learning:** Visual active classes (like `.is-active`) on filter navigations don't communicate state to screen readers. Adding `aria-current="page"` is necessary to clearly convey which filter is currently active.
**Action:** Always pair visual active classes with `aria-current="page"` or `aria-pressed="true"` (depending on interaction model) when building or modifying custom filter components. Ensure `focus-visible` styles are also present for keyboard users.
