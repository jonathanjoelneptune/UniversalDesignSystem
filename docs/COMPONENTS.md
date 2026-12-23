# Component specifications

Components share a predictable API: **semantic role, variant, size, state, label, help/error text, accessibility properties, loading behavior**. Keep component-specific values mapped to semantic tokens; don't fork styles across screens.

## State matrix (verify where applicable)
| Component | Required states | Behavior |
|---|---|---|
| Button | default, hover, active, focus-visible, disabled, loading | Label names action; prevent duplicate submission; loading announced |
| Link | default, hover, focus-visible, visited as appropriate | Actual navigation, descriptive destination |
| Text field | default, focus, disabled, invalid, filled, read-only | Persistent label, clear help/error, preserve value |
| Checkbox/radio/switch | checked/unchecked, focus, disabled | Correct semantics; switch for immediate settings, checkbox for selections |
| Select/combobox | closed, open, selected, empty, invalid | Keyboard and screen-reader operability; prefer native if custom isn't needed |
| Tabs | active/inactive, focus | Arrow-key tab navigation where using tab roles; content association |
| Dialog | open/closed, loading/error if relevant | Focus management, Escape where appropriate, restore focus |
| Menu | open/closed, highlighted, disabled | Correct keyboard and escape/outside-dismiss behavior |
| Toast/status | success, warning, error, info | Non-blocking announcement; no critical info solely in transient toast |
| Table/list | loading, loaded, empty, error | Semantic structure; meaningful headers and sorting feedback |
| Card | interactive/noninteractive, selected if appropriate | Never imply clicking if not actionable |
| Progress | determinate/indeterminate | Expose progress or meaningful status; avoid fake percentages |
| Media | loading, loaded, failed | Responsive aspect ratios; captions/alt where needed |

## Anatomy and rules
### Button
Text should describe the action (“Save changes,” not “OK”). Primary button is reserved for main task in a region. Secondary and tertiary actions get lower emphasis. Destructive actions use explicit wording and warning semantics. Icon-only button needs accessible name and a recognizable symbol.

### Text inputs
Use a label above or associated with the field, optional example/format help, error adjacent to the field, and correct autocomplete/inputmode. Validate at useful moments, not on every keystroke if disruptive. Do not clear input on failure.

### Cards
Cards group content; they are not default wrappers for every heading and metric. Use one clear hierarchy. A fully clickable card must have one accessible interactive target and must not contain conflicting nested controls.

### Navigation
Prefer platform conventions (tab bars, navigation stacks, sidebars, standard back mechanisms). Show location and preserve scroll/task context where appropriate. Avoid mixing navigation links with commands.

### Dialogs
Reserve modal interactions for focused tasks and high-cost decisions. Set an informative title, explicit actions and focus management. Avoid modal-on-modal flows.

### Tables and data-dense UI
Provide headers, units, column relationships, sorting state and reasonable alignment (numbers right, text left). On mobile, reflow to cards or horizontal scrolling in a clearly scoped data region, rather than silently deleting columns.

### Empty, loading, and errors
Every data-driven feature defines: initial loading, partial loading, no data, no search results, offline, permission denied, server error and successful refresh, as relevant. Offer the next meaningful action. Use skeletons only where dimensions are known; avoid aggressive shimmer.

### AI-assisted features
Make automated behavior understandable at the point where it matters. Obtain permission before consequential external actions. Show when output is uncertain, editable or generated when relevant. Offer correction, cancellation and recovery. Design for unavailable model, timeout, malformed output and no-network fallback.
