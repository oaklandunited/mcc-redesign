## 2024-05-23 - Elementor Form Field Focus Specificity
**Learning:** In the Mecoy child theme, Elementor form fields (`.elementor-field`) handle their own focus styling via `box-shadow` and `border-color`. Applying a global `:focus-visible` rule without excluding them creates conflicting or duplicated focus outlines.
**Action:** Always use `:focus-visible:not(.elementor-field)` when applying global keyboard accessibility focus styles in this environment.
