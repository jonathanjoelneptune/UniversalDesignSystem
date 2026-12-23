# Engineering implementation guide

UDS is a set of rules and tokens, not a framework dependency. First integrate tokens with existing styling architecture; only build a shared component package once several real apps demonstrate repeated needs.

## Layering
1. **Foundations:** semantic tokens (color, type, space, radius, elevation, motion).
2. **Primitives:** typography, surface, stack, row, layout, focus indicators.
3. **Components:** buttons, fields, dialogs, navigation, data display.
4. **Patterns:** forms, search, dashboards, onboarding, empty/error states.
5. **Project theme:** brand colors, illustrations, distinctive typography, modes.
6. **Screens:** product-specific composition and business behavior.

Avoid multiple sources of truth for the same token. Prefer semantic variables (`--color-text`) over literal colors in components. Do not map color directly to status without semantic labels.

## Web integration
Include `implementation/tokens.css` before app styles. Apply semantic classes and native elements:
```html
<main class="uds-page">
  <section aria-labelledby="welcome-title" class="uds-card">
    <h1 id="welcome-title">Welcome back</h1>
    <p>Pick up where you left off.</p>
    <button type="button" class="uds-button">Continue</button>
  </section>
</main>
```
```css
@import "./tokens.css";
.uds-page { max-width: 72rem; padding: var(--space-4); margin-inline: auto; }
.uds-card { background: var(--color-surface); color: var(--color-text); border-radius: var(--radius-lg); padding: var(--space-6); }
.uds-button { min-height: 44px; padding-inline: var(--space-4); background: var(--color-accent); color: var(--color-on-accent); border: 0; border-radius: var(--radius-md); }
.uds-button:focus-visible { outline: 2px solid var(--color-focus); outline-offset: 3px; }
@media (min-width: 48rem) { .uds-page { padding: var(--space-8); } }
```
For actual apps, use their established CSS methodology, framework primitives and state handling. The example is not a production-ready button implementation.

## React / web frameworks
- Prefer semantic HTML and native controls over custom widgets.
- Centralize accessible primitives and documented variants; use stable keys and correct controlled-input behavior.
- Avoid derived state stored twice. Separate server fetch state from visual transition state.
- Protect against stale async updates, double submit and race conditions.
- Honor SSR/hydration, loading/error fallbacks and layout stability.
- Don't add a component library solely for visuals if existing tooling is sufficient.

## Native adaptations
- **iOS/macOS:** use SwiftUI/native controls, Dynamic Type, system accessibility semantics and platform navigation. Read current Apple HIG before using special materials.
- **Android:** use Material/Android conventions, scalable text, TalkBack, back navigation, insets and platform color settings. Do not force iOS navigation metaphors onto Android.
- **Desktop:** support mouse, keyboard, window resizing, menus and system preferences.

## Responsive strategy
Use content-driven breakpoints; test at 320, 375, 768, 1024, 1440 CSS px as useful samples, not universal mandatory device sizes. Test long translations, no data, large data, safe areas, on-screen keyboards, zoom and input-method differences.

## Performance budgets
Set product-specific thresholds for LCP, INP and CLS for web (consult current web.dev Core Web Vitals guidance). Minimize blocking JS, expensive shadows/backdrop filters and oversized images. Set explicit media dimensions to limit layout shift. Prefer predictable, interruptible transitions over costly animations.

## Testing pyramid
1. **Static:** token/schema consistency, lint, typecheck.
2. **Component:** semantics, keyboard operation, states, basic contrast checks.
3. **Flows:** representative success/error/offline paths and responsive screenshots.
4. **Manual:** real assistive technology, real touch/pointer devices, visual quality and reduced motion.
5. **Release:** documented evidence against quality gate.

## Token change control
Changes to token names/types require migration notes. Brand themes override semantic aliases, not component internals. Don't let a new product theme regress contrast or discoverability.
