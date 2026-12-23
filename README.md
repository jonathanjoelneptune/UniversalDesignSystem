# Universal Design System (UDS)

A platform-aware, product-agnostic design engineering standard for building clear, elegant, accessible, responsive, trustworthy applications and websites.

> **Independent project.** Inspired in part by publicly available Apple Human Interface Guidelines, but not affiliated with or endorsed by Apple. Numbers, tokens and checklists in this repository are UDS recommendations, not official Apple requirements.

## North star
**Clarity first. Familiarity over novelty. Craft through consistency. Delight without friction.**

Design should help people complete meaningful tasks confidently. Interfaces should feel intentional, perform reliably, remain legible and accessible, and adapt to context. Minimalism alone is not a goal.

## Start here
1. Read [Design philosophy](docs/DESIGN_PHILOSOPHY.md) and [mandatory rules](docs/DESIGN_RULES.md).
2. Define a project's audience, jobs-to-be-done, content model, platform and unique visual personality in [project adoption](docs/PROJECT_ADOPTION.md).
3. Reuse [tokens](tokens/tokens.json) and [CSS foundations](implementation/tokens.css); review [components](docs/COMPONENTS.md) and [interaction patterns](docs/INTERACTIONS.md).
4. Implement accessible semantics and platform conventions per [implementation](docs/IMPLEMENTATION.md), [accessibility](docs/ACCESSIBILITY.md), and [motion](docs/MOTION.md).
5. Before shipping, run the [quality gate](docs/QUALITY_GATE.md) and [review checklist](templates/PR_DESIGN_CHECKLIST.md).
6. For AI coding assistants, use [AGENTS.md](AGENTS.md).

## Standards map
| Area | File | Use |
|---|---|---|
| Product decisions | [Design philosophy](docs/DESIGN_PHILOSOPHY.md) | Why |
| Visual consistency | [Design rules](docs/DESIGN_RULES.md) | What must be true |
| Tokens | [JSON](tokens/tokens.json), [CSS](implementation/tokens.css) | Shared values |
| Components | [Components](docs/COMPONENTS.md) | Structure and states |
| Interaction | [Interactions](docs/INTERACTIONS.md) | Tasks, forms, navigation, errors |
| Motion | [Motion](docs/MOTION.md) | Behavior and reduced motion |
| Accessibility | [Accessibility](docs/ACCESSIBILITY.md) | Inclusive baseline |
| Engineering | [Implementation](docs/IMPLEMENTATION.md) | How to build and test |
| Adaptation | [Project adoption](docs/PROJECT_ADOPTION.md) | Theme without losing personality |
| Acceptance | [Quality gate](docs/QUALITY_GATE.md) | Release decision |
| Source evidence | [References](docs/REFERENCES.md) | Official and external sources |
| AI use | [AGENTS.md](AGENTS.md) | Guardrails for assistants |

## Scope and boundaries
- Works with web, iOS, Android and desktop design decisions. Platform-native conventions win where they conflict with generic examples.
- Not a ready-made UI component library or a claim of WCAG conformance. Implementation and real-device testing are required.
- No use of proprietary Apple artwork, icons, fonts, interface kits or trademarks without checking licenses and platform restrictions.
- No blanket requirement to use blur, glass, rounded cards, gradients or animation. Visual restraint should serve content.

## Governance
Version baseline: **0.1.0** (foundational specification). Changes to public tokens or mandatory rules require a short rationale, screenshots for UI changes, accessibility impact and migration notes. A team's app may override visual tokens, but not accessibility, functional feedback or interaction safety requirements.

## Source of inspiration
[Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/), [Apple design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles/), [WCAG 2.2](https://www.w3.org/TR/WCAG22/). See [source notes](docs/REFERENCES.md).
