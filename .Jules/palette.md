## 2026-06-19 - Elementor Focus States
**Learning:** Elementor form fields handle their own focus styling via `box-shadow` and `border-color`. Applying a global `:focus-visible` style without excluding `.elementor-field` causes conflicting or double focus rings.
**Action:** When adding global keyboard focus visibility (`:focus-visible`) in Elementor themes, use `:not(.elementor-field)` to preserve the native form field focus states.
