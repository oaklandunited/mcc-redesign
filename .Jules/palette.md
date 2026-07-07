## 2024-07-07 - Elementor Field Focus States
**Learning:** In the Mecoy child theme, Elementor form fields handle their own focus styling via `box-shadow` and `border-color`. Applying global `:focus-visible` styles causes conflicting focus indicators.
**Action:** Always use `:focus-visible:not(.elementor-field)` when applying global keyboard focus styles in Elementor-based themes.
