
## 2026-05-27 - shadcn/ui Component ARIA Labeling
**Learning:** shadcn/ui components like `Input`, `SelectTrigger`, and `Textarea` lack inherent `aria-label` attributes out-of-the-box when used without an explicitly linked `<label>` element (e.g., when relying on placeholders for context). This can cause them to be announced poorly by screen readers.
**Action:** Always explicitly provide an `aria-label` attribute when using form control components like `Input`, `SelectTrigger`, or `Textarea` without a visible, associated `<label>` element.

## 2024-05-18 - Star Rating Read-Only vs Interactive Accessibility
**Learning:** Screen reader users encounter a frustrating "polluted" accessibility tree when read-only star ratings are implemented using multiple disabled `<button>` elements (e.g., 5 disabled buttons for a 5-star display). It forces them to navigate through non-actionable elements.
**Action:** When a rating component supports both interactive and read-only modes, treat the screen reader flow distinctly. For read-only mode, use a container with `role="img"` and a descriptive `aria-label` (e.g., "4 out of 5 stars"), while hiding the individual stars using `aria-hidden="true"`. Reserve the `<button>` implementation exclusively for the interactive mode, ensuring they have explicit labels and `aria-pressed` attributes.
