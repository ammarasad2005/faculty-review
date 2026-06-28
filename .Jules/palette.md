
## 2024-05-18 - Star Rating Read-Only vs Interactive Accessibility
**Learning:** Screen reader users encounter a frustrating "polluted" accessibility tree when read-only star ratings are implemented using multiple disabled `<button>` elements (e.g., 5 disabled buttons for a 5-star display). It forces them to navigate through non-actionable elements.
**Action:** When a rating component supports both interactive and read-only modes, treat the screen reader flow distinctly. For read-only mode, use a container with `role="img"` and a descriptive `aria-label` (e.g., "4 out of 5 stars"), while hiding the individual stars using `aria-hidden="true"`. Reserve the `<button>` implementation exclusively for the interactive mode, ensuring they have explicit labels and `aria-pressed` attributes.

## 2026-06-28 - Accessible Inputs and Selects
**Learning:** shadcn/ui components like `<Input>` and `<SelectTrigger>` without explicit HTML labels (often using just placeholders visually) are inaccessible to screen readers without an `aria-label`. In this app, many inputs rely solely on placeholders.
**Action:** When creating text inputs or select inputs without visible `<label>` elements, explicitly add an `aria-label` to ensure accessibility.
