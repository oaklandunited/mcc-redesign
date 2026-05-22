
## 2024-05-18 - Missing Screen Reader and Keyboard Context on Custom Taxonomies and Custom Loops
**Learning:** When using custom shortcodes (like `mecoy_sector_filter`) to output filter links or wrapping standard loop items in custom class elements (`.mecoy-card`), essential accessibility hints (`aria-current="page"`) and robust keyboard interaction styles (`:focus-visible`) are easily lost because standard WP and elementor default logic doesn't automatically attach to custom markup strings.
**Action:** Always ensure that custom taxonomy generation logic manually checks `$current` state to attach `aria-current="page"`. Likewise, ensure any custom-styled interactive components explicitly define `:focus-visible` states to preserve keyboard navigation styling independently of pointer hover.
