## 2024-05-24 - Accessibility and UX Review
**Learning:** Found some potential a11y improvements across CSS and PHP files. Need to check keyboard focus styles, form required field indicators, and skip-to-content links.
**Action:** Review and implement a small UX win.

## 2026-05-10 - Focus and Active States in Elementor Widgets
**Learning:** Custom Elementor widget implementations (like buttons and category filters) often lack proper keyboard focus states (`:focus-visible`) and active-state ARIA attributes (`aria-current`). Without them, the widgets appear completely un-styled when navigating by keyboard and are confusing for screen reader users.
**Action:** Audit and update these custom implementation details across Elementor children themes, explicitly applying `:focus-visible` along with `:hover` and dynamically adding `aria-current="page"` on active filter items.
