# Professional interface craft patterns

The 20 topics below come from the user-supplied UI-tip screenshot. They are a menu of techniques, not a specification to install everything. Follow Apple HIG and project context first. Require functional, accessible alternatives to any enhanced behavior. **Required when applicable** means the underlying user need must be addressed, not necessarily via the named implementation.

| # | Technique | When to use / implementation guidance | Verification / avoid |
|---|---|---|---|
| 1 | Skeleton loading | Optional for predictable content geometry on perceptibly slow initial loads. Retain existing content on refresh. | No fake data; reserve geometry, avoid distracting shimmer, announce meaningful loading. Don't add a skeleton to fast tasks. |
| 2 | Optimistic updates | Optional for fast, reversible low-risk mutations; track pending state, reconcile with server, support rollback/retry. | Simulate failure and concurrent edits; do not show payment, permission or irreversible success before confirmation. |
| 3 | Command palette | Optional for power-user workflows with many actions; searchable commands, keyboard shortcut, close/focus restoration. | Standard navigation remains available; filter commands by permissions and reauthorize on execution. |
| 4 | Shortcut hints | Recommended where desktop shortcuts are useful; display next to commands or in contextual help. | Do not conflict with OS/browser/assistive shortcuts; actions still work without shortcuts. |
| 5 | Undo feedback | Required recovery where a reversible destructive task warrants it; implement the actual reversible transaction and accessible action. | Use undo only when reliable; allow adequate time or persistent recovery; otherwise explicit confirmation. |
| 6 | Stale-while-revalidate | Optional for data safe to cache; show prior content while updating, mark staleness if consequential. | Scope by account/tenant, invalidate on auth changes, never share private responses; verify freshness and race behavior. |
| 7 | Prerendering | Optional for public/static pages and anticipated content; measure actual navigation benefit. | Never precompute or leak private user data; account for bandwidth, freshness, and hydration. |
| 8 | BlurHash / image placeholders | Optional for image-heavy experiences; use low-cost placeholder and explicit dimensions. | Do not expose private image metadata; use existing assets; test layout stability and contrast. |
| 9 | View transitions | Optional when spatial continuity helps; progressive enhancement with feature detection. | Preserve focus and scroll, ensure fast fallback, honor reduced motion; don't delay navigation. |
| 10 | Swipe-to-dismiss sheets | Optional when standard on platform; make dismissal discoverable. | Provide close button/keyboard alternative; guard unsaved work; test gestures and scroll conflicts. |
| 11 | Interruptible animation | Required for animation that could block input; allow cancellation, reversals and current-state reconciliation. | Rapid presses/back actions must stay coherent; no stale callbacks overriding state. |
| 12 | Predictive back | Platform-specific, use native Android back integration where available; preserve task state and destination preview. | Test real back gestures/hardware buttons and unsaved changes; don't imitate when unsupported. |
| 13 | Hit slop / enlarged target | Required to satisfy target and input needs: enlarge interactive area without necessarily enlarging glyph. | Ensure accessible bounds and no overlapping targets; test edge taps. WCAG and platform requirements apply. |
| 14 | Safe area insets | Required where device cutouts, bars or keyboards may obscure controls. Use native insets or CSS env(safe-area-inset-*) as applicable. | Test notches, home indicators, keyboard, rotation, split-screen, sticky elements. |
| 15 | One-time-code autofill | Recommended if OTP is genuinely required; use platform autofill/input semantics and allow paste. | Codes expire, are single-use and attempts limited; never log codes. Prioritize stronger authentication where appropriate. |
| 16 | Tabular numerals | Recommended for aligned changing or comparable values such as tables and clocks. | Preserve readable formatting/units; avoid forcing tabular digits into all prose. |
| 17 | Balanced headlines | Optional for short headings; CSS text-wrap: balance with fallback or thoughtful line breaks. | Test translations, zoom and narrow widths; never hide content or enforce awkward breaks. |
| 18 | Continuous corners | Optional geometry refinement for compatible native/custom surfaces; ordinary radii are fine. | Keep corner treatment consistent; don't import proprietary assets or waste compute on a subtle visual effect. |
| 19 | Idempotency keys | Required for retryable high-impact operations where duplication is unsafe: backend deduplicates by scoped operation/key, stores outcome, checks payload consistency. | Test retry, timeout and concurrency. UI disabling alone is insufficient; use transactional constraints. |
| 20 | Submenu intent / safe triangle | Optional in pointer-driven nested menus when diagonal pointer paths would dismiss the intended submenu; use accessible menu library/pointer intent. | Keyboard/touch must work; not touch-only default; avoid needless delay or complex custom tracking. |

## Additional high-value craft practices
- Stable content layout; reserve image/video geometry; do not shift focus or scroll on background refresh.
- Accessible input affordances, native autofill, clear errors, saved drafts and meaningful status announcements.
- Avoid duplicated network requests, cancel stale requests, cap work, handle slow connections and keep responsive interactions.
- Keyboard navigation, focus restoration, deep links, URL-backed filter state when appropriate, and predictable Back behavior.
- Design complete states for offline, permission denied, partial success and service unavailable. Test transitions between these.
- Responsive type and content-driven layout, appropriate density, consistent iconography and support for locale/units.
- When measurement is available, evaluate real-user Core Web Vitals and device-specific performance, not only a local desktop score.
- Avoid adding packages or complex custom interaction mechanisms unless their measurable benefit justifies the maintenance cost.

## Adoption
For each selected pattern record the user problem, platform, fallback, security impact, failure mode, and test. If there is no user problem, do not add the technique.

## Motion recipe reference
For relevant interaction patterns, see [Transitions.dev integration](../skills/transitions-dev/README.md). Select a single applicable recipe or existing native transition; retain the state semantics, security, reduced-motion fallback and testing guidance in the table above. Use the design-system skill for component states and the polish skill for tuning existing motion. Do not install the whole library or add decorative motion as a default.
