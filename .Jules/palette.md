
## 2024-05-18 - Star Rating Read-Only vs Interactive Accessibility
**Learning:** Screen reader users encounter a frustrating "polluted" accessibility tree when read-only star ratings are implemented using multiple disabled `<button>` elements (e.g., 5 disabled buttons for a 5-star display). It forces them to navigate through non-actionable elements.
**Action:** When a rating component supports both interactive and read-only modes, treat the screen reader flow distinctly. For read-only mode, use a container with `role="img"` and a descriptive `aria-label` (e.g., "4 out of 5 stars"), while hiding the individual stars using `aria-hidden="true"`. Reserve the `<button>` implementation exclusively for the interactive mode, ensuring they have explicit labels and `aria-pressed` attributes.

## 2024-05-19 - Shadcn Form Controls Context
**Learning:** `shadcn/ui` components like `<Input>`, `<SelectTrigger>`, and `<Textarea>` often lack accessible names when they are used independently of a visible `<Label>` or `FormField` wrapper (e.g., when relying purely on placeholders or context like in search bars and standalone paginations).
**Action:** Always explicitly provide an `aria-label` attribute when using raw input components without an associated `<label>`, ensuring screen readers can correctly identify the component's purpose.
