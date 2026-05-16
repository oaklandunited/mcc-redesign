## 2026-05-16 - Taxonomy Filter Accessibility
**Learning:** Custom taxonomy filters styled as simple links lack the structural semantic relationship of an active state. Relying only on a CSS class (like `.is-active`) for visual changes leaves screen reader users guessing which filter is currently active.
**Action:** Always add `aria-current="page"` (or `aria-current="true"`) dynamically to the active filter item. Also ensure these custom link components have a clear `:focus-visible` state since they are interactive navigation elements.
