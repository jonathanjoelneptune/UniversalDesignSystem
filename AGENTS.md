# Instructions for coding assistants

Read `README.md`, `docs/DESIGN_RULES.md`, `docs/ACCESSIBILITY.md`, `docs/QUALITY_GATE.md` before editing UI. Read only the relevant specialized document for the task. This repository defines a cross-project standard, not an instruction to copy Apple's visual appearance.

## Decision order
1. User goal, product constraints, security, accessibility and reliability.
2. Existing product patterns and platform-native conventions.
3. Reusable semantic components and shared tokens.
4. Distinct project personality, with no decorative complexity.
5. Extra polish and motion only after core behavior works.

## Required behavior
- Inspect current screen, routes, components, tokens, responsive behavior and test setup **before** editing. No speculative rewrites.
- Preserve existing features, information architecture and application personality unless scope explicitly requires changing them.
- Make the smallest coherent change. Prefer existing components and variables; do not introduce a competing design system.
- Define content hierarchy and primary user task. Give every new element a purpose.
- Use semantic elements, accessible names, correct keyboard behavior and visible focus. Do not use clickable divs for buttons.
- Provide default, hover (where applicable), pressed, focus-visible, disabled, loading, success, empty and error states appropriate to the component.
- Avoid fixed-size assumptions. Verify narrow/mobile, wide/desktop, 200% text zoom and both supported color schemes.
- Never use motion as the only indicator. Honor reduced-motion, and avoid layout shifts.
- Keep color contrast and touch target checks in the acceptance criteria.
- Do not add heavy gradients, glass, shadows, icon-only controls or animations merely to make UI look 'premium'.
- No new dependencies without explicit need; no cloning proprietary resources.
- Separate UDS opinions from official platform or accessibility requirements.
- Do not say a design has been tested unless tests were run.

## Implementation workflow
1. Baseline: note task, affected screens, project tokens and existing behavior.
2. Design: outline information hierarchy, states, responsiveness and keyboard path.
3. Implement: small coherent patch; reuse primitives.
4. Verify: run lint/typecheck/tests where available; manually inspect state matrix and breakpoints.
5. Report: summarize files, visual/behavioral changes, tests run, known limitations, and any migration risk.

## Definition of done
Pass `docs/QUALITY_GATE.md`; attach before/after screenshots when visual layout changes. If a check cannot run, disclose it and create a focused follow-up rather than claiming compliance.

## Short prompt for other projects
"Follow the Universal Design System repository's AGENTS.md and relevant docs. Preserve this product's identity. Build for clarity, semantic accessibility, responsive behavior, restrained motion and testable states; use existing project components before adding new ones."
