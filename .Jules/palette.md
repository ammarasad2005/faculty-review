
## 2024-05-18 - Star Rating Read-Only vs Interactive Accessibility
**Learning:** Screen reader users encounter a frustrating "polluted" accessibility tree when read-only star ratings are implemented using multiple disabled `<button>` elements (e.g., 5 disabled buttons for a 5-star display). It forces them to navigate through non-actionable elements.
**Action:** When a rating component supports both interactive and read-only modes, treat the screen reader flow distinctly. For read-only mode, use a container with `role="img"` and a descriptive `aria-label` (e.g., "4 out of 5 stars"), while hiding the individual stars using `aria-hidden="true"`. Reserve the `<button>` implementation exclusively for the interactive mode, ensuring they have explicit labels and `aria-pressed` attributes.

## 2024-05-19 - Clear Buttons for Search Inputs and Dynamic Padding
**Learning:** Adding absolute positioned icons (like clear buttons or search icons) inside `Input` components often leads to text overlapping the icons if users type long queries. Furthermore, form inputs reliant on placeholders without visible labels require explicit `aria-label`s for screen readers.
**Action:** Always complement absolutely positioned icons in inputs with appropriate padding (e.g., `pl-10` for left icons, `pr-10` for right icons). Additionally, whenever an `<Input>`, `<SelectTrigger>`, or `<Textarea>` is used without a wrapping `<label>`, explicitly add an `aria-label` attribute. When implementing clear buttons, ensure they have `type="button"` and their own `aria-label`.
