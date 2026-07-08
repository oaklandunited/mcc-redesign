## 2026-07-08 - Elementor Focus Styles Override
**Learning:** In the Mecoy child theme, Elementor form fields manage their own focus styles using box-shadow and border-color, which conflict with generic global focus outlines.
**Action:** Use `:focus-visible:not(.elementor-field)` when applying global focus styles to ensure custom component states aren't overridden.
