# Release quality gate

A change is **not design complete** until its user task works under normal, error and accessibility conditions. These are UDS project requirements, not official Apple certification criteria.

## P0 — Block release if failed
- Primary user flow works with valid input; no known data-loss or destructive surprises.
- Navigation and all key actions reachable by keyboard or appropriate assistive input.
- Correct labels/semantics/focus visibility and no focus trap.
- Relevant WCAG 2.2 AA contrast and target/reflow checks completed.
- Responsive layout has no blocking overlaps, clipping or inaccessible controls.
- Loading, error and empty states recover correctly; users understand what happened.
- Reduced-motion preference honored; no flashing/inaccessible animated-only information.
- Privacy/permission consequences explicit where relevant.
- No fake data, fake success feedback, broken link or untested claim of completed action.

## P1 — Fix before ordinary release unless explicitly accepted
- Distinct hierarchy and clear primary action.
- Consistent token usage, iconography and copy.
- Defined component state coverage (including disabled and failure).
- Good touch target comfort, text scaling and large-content resilience.
- No jarring layout shift or sluggish interaction.
- Current platform conventions respected.
- Screenshots reviewed at representative viewport sizes and color themes.

## P2 — Polish after fundamentals
- Fine-tuned easing and spatial continuity.
- Optical spacing refinements.
- Subtle elevation, carefully controlled translucency and extra delight.
- Optional brand expression improvements.

## Required evidence
| Evidence | Acceptable proof |
|---|---|
| Functional | Tested task path and observed result |
| Static | Lint/typecheck or reason not available |
| Accessibility | Automated audit plus keyboard/manual screen-reader notes |
| Responsive | Screenshots or recorded review at relevant sizes |
| States | Loading/error/empty/success check |
| Motion | Reduced-motion verified |
| Performance | No measurable regression or relevant profiling |
| Changes | Files, scope and migration notes |

## Review scorecard (optional)
Score clarity, navigation, hierarchy, consistency, accessibility, feedback, responsiveness, performance and craft from 0–3. **A score never overrides a P0 blocker.** Use trends to identify recurring design debt.

## Suggested PR acceptance comment
"Purpose: … | Screens: … | States tested: … | Keyboard/AT: … | Viewports: … | Light/dark: … | Reduced motion: … | Automated tests: … | Known gaps: …"
