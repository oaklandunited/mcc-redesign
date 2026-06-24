## 2026-06-24 - Global focus-visible styles exception
**Learning:** In the Mecoy child theme, Elementor form fields (`.elementor-field`) handle their own focus styling via `box-shadow` and `border-color`. When applying global `:focus-visible` styles for keyboard navigation accessibility, an explicit exception must be made for these fields to avoid visual conflicts.
**Action:** Add global `:focus-visible` outline but reset it for `.elementor-field` when implementing keyboard focus states.
