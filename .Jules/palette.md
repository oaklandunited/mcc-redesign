
## 2024-05-23 - Custom Filter active state needs aria-current
**Learning:** When using custom markup to build navigation or taxonomy filters where an `is-active` class provides visual styling, screen readers need an equivalent programmatic signal. Without it, visually impaired users cannot tell which filter is currently active.
**Action:** Always append `aria-current="page"` (or `aria-current="true"` depending on context) alongside the visual `is-active` CSS class to ensure the active state is announced.
