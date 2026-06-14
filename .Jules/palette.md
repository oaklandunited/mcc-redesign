## 2024-06-14 - Global Keyboard Focus State
**Learning:** In Elementor-based WordPress child themes, adding a global `:focus-visible` can conflict with Elementor's native form fields (`.elementor-field`) which handle their own complex focus styling via box-shadow and border-color.
**Action:** When applying global accessibility focus indicators, explicitly exclude `.elementor-field` using `:not()` to prevent double-focus rings and preserve the builder's form design system.
