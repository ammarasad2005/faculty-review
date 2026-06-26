
## 2024-05-18 - Star Rating Read-Only vs Interactive Accessibility
**Learning:** Screen reader users encounter a frustrating "polluted" accessibility tree when read-only star ratings are implemented using multiple disabled `<button>` elements (e.g., 5 disabled buttons for a 5-star display). It forces them to navigate through non-actionable elements.
**Action:** When a rating component supports both interactive and read-only modes, treat the screen reader flow distinctly. For read-only mode, use a container with `role="img"` and a descriptive `aria-label` (e.g., "4 out of 5 stars"), while hiding the individual stars using `aria-hidden="true"`. Reserve the `<button>` implementation exclusively for the interactive mode, ensuring they have explicit labels and `aria-pressed` attributes.
## 2024-05-19 - Accessible Form Controls and Pagination
**Learning:** shadcn/ui SelectTrigger components require explicit aria-labels when used without a visible label, similarly pagination arrow buttons require screen-reader labels to indicate direction (Previous/Next) instead of relying solely on the icon.
**Action:** Always provide explicit aria-labels for SelectTriggers and icon-only pagination buttons to ensure proper screen reader navigation context.
