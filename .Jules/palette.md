## 2024-05-14 - Active State vs Programmatic State in Taxonomy Filters
**Learning:** Taxonomy filters (like sector or category filters) often rely solely on visual classes (e.g., `.is-active`) to indicate selection, completely leaving out screen reader users who cannot see the visual change.
**Action:** When auditing or building filter components, always ensure visual active states are paired with `aria-current="page"` (or `aria-current="true"`) to programmatically announce the active selection to assistive technologies.
