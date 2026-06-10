## 2024-10-24 - Global Focus Styles with Elementor
**Learning:** Elementor form fields (`.elementor-field`) handle their own focus styling via `box-shadow` and `border-color` in this theme. Applying a naive global `:focus-visible` breaks their custom styling.
**Action:** Always use `:focus-visible:not(.elementor-field)` when implementing keyboard focus indicators in Elementor-based themes.
