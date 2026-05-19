## 2026-05-19 - ARIA current vs active classes in custom shortcodes
**Learning:** Custom WordPress/Elementor shortcodes that generate navigation (like taxonomy filters) often manage visual state (e.g., `is-active` class) but miss the semantic state (`aria-current="page"`), breaking accessibility for screen readers.
**Action:** Always check custom shortcodes that generate links/menus to ensure `aria-current` or similar semantic states are applied alongside visual active classes.
