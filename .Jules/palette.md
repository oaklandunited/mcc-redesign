## 2024-05-24 - Elementor Form Field Focus Handling
**Learning:** Elementor form fields (`.elementor-field`) handle their own focus styling via `box-shadow` and `border-color` in the Mecoy child theme. Applying a naive global `:focus-visible` rule conflicts with these native focus states.
**Action:** Use `:focus-visible:not(.elementor-field)` when applying global focus indicators to preserve Elementor's native input focus states.
