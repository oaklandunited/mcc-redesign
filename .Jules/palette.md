## 2024-05-18 - Missing Focus Visible Styles
**Learning:** The Mecoy child theme has some basic `:focus` styling for the `.skip-link` and `.mecoy-form .elementor-field` but lacks a global `:focus-visible` outline for keyboard navigators (specifically links, buttons, and other interactive elements). We should implement a global `:focus-visible` rule, excluding `.elementor-field` as it handles its own via `box-shadow` and `border-color`.
**Action:** Add a global `:focus-visible` style to `mecoy-child/style.css` using the navy brand token.
