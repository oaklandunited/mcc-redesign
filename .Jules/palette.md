## 2024-06-29 - Exclude Elementor Fields from Global Focus Styles
**Learning:** In the Mecoy child theme, Elementor form fields handle their own focus styling via box-shadow and border-color. Applying a global :focus-visible outline breaks or conflicts with this design.
**Action:** Always exclude `.elementor-field` when applying global `:focus-visible` styles to ensure custom component focus states are preserved.
