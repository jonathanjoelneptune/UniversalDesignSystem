# Mandatory design rules

**MUST** = gate for all projects. **SHOULD** = default, with justified exceptions. **MAY** = optional expression. Numeric values below are UDS defaults rather than Apple-mandated values.

## Information hierarchy
- MUST identify one primary task/action per view or coherent work area; don't style unrelated actions equally.
- MUST use meaningful headings, grouping and reading order that matches visual hierarchy.
- MUST preserve critical information in scannable text. Avoid hiding needed context behind hover-only disclosure.
- SHOULD aim for a limited set of meaningful surface types (canvas, raised, overlay), not nested-card overload.
- SHOULD use whitespace to group; don't fill every empty area.

## Spacing and geometry
- SHOULD build on 4px steps with common 8/12/16/24/32/48px values; special optical adjustments are acceptable.
- SHOULD use 16px mobile page gutters and 24–40px desktop gutters as starting points, then adapt by context.
- SHOULD cap long-form reading width near 65–75 characters; wider dashboards can use grids.
- MUST avoid clipped text, overlapping elements and horizontal page overflow at supported viewports and enlarged text.
- MUST align edges on meaningful grids; don't force identical card heights when content requires growth.
- SHOULD use radius scales intentionally, e.g. 8 for controls, 12 for panels, 16 for larger cards.

## Typography
- MUST use semantic size and weight hierarchy, legible line-height and real text (not text baked into images).
- MUST support user text enlargement. On web, avoid locking text to non-scaling containers.
- SHOULD use 1–2 font families; default to platform/system sans for UI unless brand requires otherwise.
- SHOULD use body text of approximately 16 CSS px on web, with ~1.4–1.6 line-height.
- SHOULD use tabular numerals for comparative numeric data and sentence case for routine labels.
- MUST not communicate status by font weight or color alone.

## Color and appearance
- MUST use semantic roles (text, surface, border, accent, danger, success), not hard-coded color meanings throughout components.
- MUST meet accessibility contrast requirements; see `ACCESSIBILITY.md`.
- MUST support visible interaction affordances in light and dark contexts when the project supports both.
- SHOULD limit accent colors and use restrained elevation, backgrounds and borders.
- MAY use glass/translucency only where legibility, contrast and performance remain robust; never as a default decoration.
- MUST use readable text and indicators against real imagery, not only ideal mockups.

## Icons and imagery
- MUST pair unfamiliar/ambiguous icons with labels or accessible descriptions; do not make core actions icon-guessing tasks.
- SHOULD use one coherent icon family, consistent stroke/optical size and consistent metaphor.
- MUST provide alt text for informative images and decorative hiding for redundant imagery.
- SHOULD favor authentic, purposeful imagery over generic filler.
- MUST check licenses for icons, fonts, illustrations and brand marks.

## Navigation and interaction
- MUST make navigation location, back behavior and selected state understandable.
- MUST expose interaction feedback with no silent failure and no unexpectedly disappearing content.
- MUST not make hover the only way to use essential actions.
- MUST protect destructive actions with suitable confirmation or undo.
- SHOULD make common actions reachable with minimal steps, without sacrificing clarity.
- SHOULD retain form entries when validation/server requests fail.

## Responsive behavior
- MUST design by content constraints rather than only device labels.
- MUST test narrow, intermediate and wide layouts, portrait/landscape when relevant, and zoom.
- SHOULD prefer reflow over arbitrary truncation or hidden actions.
- SHOULD account for safe areas, software keyboards, pointer/keyboard/touch differences and reduced motion.

## Copy
- MUST use specific and actionable wording, including errors and empty states.
- SHOULD say what happened, what to do next and whether anything was lost.
- SHOULD avoid promotional fluff, technical errors and unexplained acronyms in user-facing paths.

## Anti-patterns
No fake click targets; no navigation surprise; no modal chains; no excessive confirmation; no placeholder-only labels; no auto-playing distracting motion; no loading spinner with no path to recovery; no inaccessible icon-only action; no fragile fixed-height text containers; no design changes that conceal functionality just to look cleaner.

## Precedence and AI-generated design review
HIG-aligned philosophy and platform conventions govern design; mandatory security, accessibility and reliability constraints apply first. Use [AI design anti-patterns](AI_DESIGN_ANTIPATTERNS.md) to audit unnecessary decoration, generic layout, filler copy and missing real-world states. Use [interface craft patterns](INTERFACE_CRAFT_PATTERNS.md) only for a validated task. No card, gradient, pill, skeleton or glass material is inherently wrong.

## Security and privacy
MUST satisfy relevant [security-by-design controls](SECURITY_BY_DESIGN.md). Treat clients/model output as untrusted, enforce authorization and high-impact business logic at trusted boundaries; protect secrets, private data, sessions, retries and recovery. Design informed user consent and truthful status before adding visual polish. Review [risk catalog](SECURITY_RISK_CATALOG.md).
