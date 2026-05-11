## 2024-05-13 - Taxonomy Filter Attributes
**Learning:** Custom taxonomy filters often rely solely on visual classes (like `.is-active`) to indicate the selected state, which leaves screen reader users without context of their current selection within a filter group.
**Action:** Always verify that custom loop/filter components apply `aria-current="page"` (or `aria-current="true"`) to the currently active element in parallel with visual active classes.
