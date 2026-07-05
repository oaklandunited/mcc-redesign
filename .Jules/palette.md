## 2024-07-05 - Global Focus Visible Styles
**Learning:** The Elementor .elementor-field handles its own focus styling via box-shadow and border-color, so a global :focus-visible selector needs an exclusion rule (:not(.elementor-field)) to prevent conflicting outlines.
**Action:** Implemented a global :focus-visible rule using --mecoy-navy for clear keyboard navigation feedback while respecting component-specific focus states.
