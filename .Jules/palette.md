## 2024-05-20 - Accessible Taxonomy Filters
**Learning:** For taxonomy filters using standard anchors (`<a>`) mapped to `is-active` state, standardizing `.is-active` coupling with `aria-current="page"` and `:focus-visible` styling ensures state is properly communicated to screen readers while adding clear keyboard navigation to the taxonomy components without breaking visual styling.
**Action:** Always include `aria-current="page"` dynamically via PHP and add `:focus-visible` states when building custom filter bars.
