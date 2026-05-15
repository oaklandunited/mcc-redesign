## 2024-05-15 - Dynamic Taxonomy Filter Accessibility
**Learning:** Screen reader users often cannot perceive visual state changes in custom UI elements like dynamic taxonomy filter bars (e.g., Results Hub sector filter) when built purely with CSS classes like `is-active`.
**Action:** When creating or modifying dynamic link-based filter bars, always ensure the active state is communicated semantically by appending `aria-current="page"` to the currently active filter link.
