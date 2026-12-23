# Universal Design System (UDS)

A platform-aware, product-agnostic design engineering standard for building clear, elegant, accessible, responsive, trustworthy applications and websites.

> **Independent project.** Inspired in part by publicly available Apple Human Interface Guidelines, but not affiliated with or endorsed by Apple. Numbers, tokens and checklists in this repository are UDS recommendations, not official Apple requirements.

## North star
**Clarity first. Familiarity over novelty. Craft through consistency. Delight without friction.**

Design should help people complete meaningful tasks confidently. Interfaces should feel intentional, perform reliably, remain legible and accessible, and adapt to context. Minimalism alone is not a goal.

## Decision precedence

1. Security, privacy, data integrity, functional correctness and accessibility are mandatory constraints.
2. Apple-inspired purpose, agency, responsibility, familiarity, flexibility, simplicity, craft and delight guide design decisions, with native platform conventions.
3. UDS visual standards and project-specific identity implement those principles.
4. Professional interface patterns and anti-pattern heuristics improve quality only when they support a real task. No visual trend or technique overrides the HIG-aligned principles.

## Start here
1. Read [Design philosophy](docs/DESIGN_PHILOSOPHY.md) and [mandatory rules](docs/DESIGN_RULES.md).
2. Define a project's audience, jobs-to-be-done, content model, platform and unique visual personality in [project adoption](docs/PROJECT_ADOPTION.md).
3. Reuse [tokens](tokens/tokens.json) and [CSS foundations](implementation/tokens.css); review [components](docs/COMPONENTS.md) and [interaction patterns](docs/INTERACTIONS.md).
4. Implement accessible semantics and platform conventions per [implementation](docs/IMPLEMENTATION.md), [accessibility](docs/ACCESSIBILITY.md), and [motion](docs/MOTION.md). For motion-specific work, consult the [Transitions.dev integration](skills/transitions-dev/README.md).
5. Audit relevant screens using [AI design anti-patterns](docs/AI_DESIGN_ANTIPATTERNS.md); select only applicable [craft patterns](docs/INTERFACE_CRAFT_PATTERNS.md).
6. Define trust boundaries, data sensitivity and security controls before building with [security by design](docs/SECURITY_BY_DESIGN.md) and the [risk catalog](docs/SECURITY_RISK_CATALOG.md).
7. Before shipping, run the [quality gate](docs/QUALITY_GATE.md), [design review](templates/PR_DESIGN_CHECKLIST.md) and [security review](templates/SECURITY_REVIEW.md) as appropriate.
8. For AI coding assistants, use [AGENTS.md](AGENTS.md).

## Standards map
| Area | File | Use |
|---|---|---|
| Product decisions | [Design philosophy](docs/DESIGN_PHILOSOPHY.md) | Why |
| Visual consistency | [Design rules](docs/DESIGN_RULES.md) | What must be true |
| Tokens | [JSON](tokens/tokens.json), [CSS](implementation/tokens.css) | Shared values |
| Components | [Components](docs/COMPONENTS.md) | Structure and states |
| Interaction | [Interactions](docs/INTERACTIONS.md) | Tasks, forms, navigation, errors |
| Motion | [Motion](docs/MOTION.md) | Behavior and reduced motion |
| External motion skills | [Transitions.dev integration](skills/transitions-dev/README.md) | Official skill selection, installation, licensing and verification |
| Accessibility | [Accessibility](docs/ACCESSIBILITY.md) | Inclusive baseline |
| Engineering | [Implementation](docs/IMPLEMENTATION.md) | How to build and test |
| Adaptation | [Project adoption](docs/PROJECT_ADOPTION.md) | Theme without losing personality |
| AI-design review | [Anti-patterns](docs/AI_DESIGN_ANTIPATTERNS.md) | 54 practical heuristics |
| Interaction craft | [Craft patterns](docs/INTERFACE_CRAFT_PATTERNS.md) | 20 technique decisions + additional practices |
| Security architecture | [Security by design](docs/SECURITY_BY_DESIGN.md) | 25 baseline control groups |
| Security risks | [Risk catalog](docs/SECURITY_RISK_CATALOG.md), [review template](templates/SECURITY_REVIEW.md) | 20 screenshot risks + additional risks |
| Acceptance | [Quality gate](docs/QUALITY_GATE.md) | Release decision |
| Source evidence | [References](docs/REFERENCES.md) | Official and external sources |
| AI use | [AGENTS.md](AGENTS.md) | Guardrails for assistants |

## Scope and boundaries
- Works with web, iOS, Android and desktop design decisions. Platform-native conventions win where they conflict with generic examples.
- Not a ready-made UI component library or a claim of WCAG conformance. Implementation and real-device testing are required.
- No use of proprietary Apple artwork, icons, fonts, interface kits or trademarks without checking licenses and platform restrictions.
- No blanket requirement to use blur, glass, rounded cards, gradients or animation. Visual restraint should serve content.

## Governance
Version baseline: **0.3.0** (motion skill integration; foundational tokens remain at 0.1.0). Changes to public tokens or mandatory rules require a short rationale, screenshots for UI changes, accessibility impact and migration notes. A team's app may override visual tokens, but not security, privacy, accessibility, functional feedback or interaction safety requirements.

## Source of inspiration
[Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/), [Apple design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles/), [WCAG 2.2](https://www.w3.org/TR/WCAG22/). Security references: [OWASP ASVS](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/projects/top-ten), [NIST SSDF](https://csrc.nist.gov/Projects/ssdf). See [source notes](docs/REFERENCES.md).
