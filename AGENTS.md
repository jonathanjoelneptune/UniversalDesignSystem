# Instructions for coding assistants

Read `README.md`, `docs/DESIGN_RULES.md`, `docs/ACCESSIBILITY.md`, `docs/QUALITY_GATE.md` before editing UI. For work touching authentication, data, APIs, storage, network, deployment, AI or external integrations, also read `docs/SECURITY_BY_DESIGN.md` and relevant `docs/SECURITY_RISK_CATALOG.md` entries before implementation. For UI design or a “de-AI” review, consult `docs/AI_DESIGN_ANTIPATTERNS.md`; use `docs/INTERFACE_CRAFT_PATTERNS.md` selectively. Read only specialized documents relevant to the task. This repository defines a cross-project standard, not an instruction to copy Apple's visual appearance.

## Decision order
1. User goal, product constraints, security, accessibility and reliability.
2. HIG-aligned design philosophy and platform-native conventions; preserve established product patterns where consistent with those principles.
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

## Security and craft requirements
- Security/privacy/accessibility and data integrity cannot be traded for cosmetic simplicity. For every applicable change, identify assets, trust boundaries, roles, untrusted inputs and negative tests.
- Authorization, trusted pricing/entitlements, data isolation and transaction integrity MUST be enforced server-side or at a trusted native boundary; never rely on UI restrictions, route guards or AI instructions.
- Use vetted authentication, scoped credentials, safe input/output handling, private-by-default storage, supported dependencies, and safe production configuration. Keep secrets out of client code, Git and logs.
- For AI features, treat model input/output as untrusted; enforce tool authorization, validated arguments, data scope and budgets independently. Require meaningful consent for relevant data use or consequential external actions.
- Check relevant security evidence with `templates/SECURITY_REVIEW.md`; explicitly record gaps and block material security failures. Do not imply security certification.
- Avoid generic UI decoration, filler labels/copy, false metrics and dead controls. Preserve purposeful styles. Choose craft techniques only when they meet a specific task or platform need; do not add them as a cargo-cult checklist.
- Use a targeted audit and minimal changes. Existing features and truthful AI/privacy disclosures must remain intact.

## Motion-specific workflow
- Read [UDS motion guidance](docs/MOTION.md) and the [Transitions.dev integration](skills/transitions-dev/README.md) for transitions, component state animation, gesture feedback or motion audits.
- Use the official `transitions-ds` skill for component design; `transitions-dev` for a targeted recipe; `transitions-polish` for existing animations. Installation is per consuming project, optional and subject to verified licensing/provenance. Do not install or vendor the entire library into UDS.
- Prefer existing native/project patterns and motion tokens; map selected recipes by intent. Do not introduce a competing global token scale or override Apple-inspired principles, accessibility, security or product requirements.
- Audit before changing, then apply only scoped, justified motion. Verify rapid toggles/reversal, reduced motion, focus and keyboard, real loading/error/success states, and responsive performance. Record source/revision where external code is adopted.
- Do not run external tooling, connect paid/hosted services, inject live scripts or transmit code/data without applicable authorization; never fabricate progress or success through animation.

## Implementation workflow
1. Baseline: note task, affected screens, project tokens, existing behavior and applicable security risks.
2. Design: outline information hierarchy, states, responsiveness and keyboard path.
3. Implement: small coherent patch; reuse primitives.
4. Verify: run lint/typecheck/tests where available; manually inspect state matrix and breakpoints; perform applicable negative security and authorization checks in authorized test environments.
5. Report: summarize files, visual/behavioral changes, tests run, known limitations, and any migration risk.

## Definition of done
Pass `docs/QUALITY_GATE.md`, including applicable security controls; attach before/after screenshots when visual layout changes. If a check cannot run, disclose it and create a focused follow-up rather than claiming compliance.

## Short prompt for other projects
"Follow the Universal Design System repository's AGENTS.md and relevant docs. Preserve this product's identity. Build for clarity, semantic accessibility, responsive behavior, restrained motion, testable states and security by design; use existing project components before adding new ones."
