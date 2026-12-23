# Transitions.dev — approved external motion skill integration

Status: approved as an optional, task-specific design resource under UDS 0.3.0. This is a UDS integration guide, not an official Transitions.dev skill distribution.

## Verified source and license

- Official site: [Transitions.dev skills](https://transitions.dev/skill) and [installation](https://transitions.dev/detail.html?doc=installation-agent).
- Publisher: Jakub Antalik; official repository: [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev).
- Reviewed upstream revision: [`b5a62e101c4dab56a63be5fd7839378131ebbeb7`](https://github.com/Jakubantalik/transitions.dev/tree/b5a62e101c4dab56a63be5fd7839378131ebbeb7).
- [License at reviewed revision](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/LICENSE) and [current terms](https://transitions.dev/terms.html).
- The license permits free skills and transition snippets in personal/commercial products, with modification and shipment as part of the product. It restricts redistribution of the library itself; separate conditions apply to templates, themes, kits and premium material. The tooling's MIT license does not extend to the transition and skill library.
- UDS deliberately does not vendor, mirror or bundle the official skill payload, recipes, branded assets or proprietary premium files in its public repository. Install the official skill directly in the intended consuming project's local agent environment. Preserve applicable attribution and license notices; only incorporate recipes actually needed by the product. Check current terms and obtain appropriate permission/plan before redistributing templates or using paid material.

## Which official skill to use

| Skill | Use | Verified upstream entry |
| --- | --- | --- |
| `transitions-ds` | Default for design-system component states, motion audit and component-library adapters | [Skill](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/skills/transitions-ds/SKILL.md) |
| `transitions-dev` | Specific product transitions and the free pattern library | [Skill](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/skills/transitions-dev/SKILL.md) |
| `transitions-polish` | Improve existing motion, timing and easing without adding unnecessary effects | [Skill](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/skills/transitions-polish/SKILL.md) |

The optional generative-effects skill is not part of the default UDS workflow. The Pro library, hosted Motion Agent, Refine injection, MCP and account connections are not installed or authorized by this standard.

## Installation (per consuming project, not the UDS repository)

The publisher documents the following installation via the Skills CLI. From the consuming project's root, after confirming package provenance, current upstream revision, and intended install scope, select only the needed skill:

```sh
npx skills add Jakubantalik/transitions.dev -s transitions-ds
npx skills add Jakubantalik/transitions.dev -s transitions-dev
npx skills add Jakubantalik/transitions.dev -s transitions-polish
```

Run only the relevant command(s), not all by default. The publisher also documents `npx skills add Jakubantalik/transitions.dev` for the library; UDS prefers explicit selection to avoid unrelated installs. These commands may fetch newer upstream content than the reviewed commit. Review changes and licensing first; for reproducible review, consult the pinned links above and record the actually installed revision (do not call an unverified checkout pinned). Select the intended agent and project scope, rather than global installation unless explicitly requested. Confirm the expected skill is present and inspect the resulting changes, including whether the installer created agent-specific directories or links. Keep third-party skill payloads out of public redistribution.

Do not automatically execute an installer, add a dependency, run remote code, authenticate a hosted service, or transmit repository content merely because motion work was requested. Follow UDS security review, trusted toolchain and user authorization requirements. If the official skill cannot be installed, use the verified source references as an advisory resource or follow [UDS motion guidance](../../docs/MOTION.md); disclose the limitation.

## UDS integration workflow

1. Read [MOTION.md](../../docs/MOTION.md), [ACCESSIBILITY.md](../../docs/ACCESSIBILITY.md), [QUALITY_GATE.md](../../docs/QUALITY_GATE.md), and the relevant project rules. Security, accessibility, functional correctness, native conventions and Apple-inspired design philosophy override any conflicting recipe.
2. Inventory current components, state changes, styles, motion tokens, viewport constraints and actual task. Use the upstream review/scan workflow for suggestions; keep audits read-only until scoped changes are authorized.
3. Select one suitable transition per change, or no motion. Prefer standard CSS/native primitives and existing components; choose a recipe only if it clarifies cause, state, orientation or feedback. No blanket animation of all elements.
4. Adapt selectively: map duration by intent to existing UDS/project motion tokens (`--motion-fast`, `--motion-normal`, `--motion-slow`), preserve semantic selectors and namespacing, and avoid adding a conflicting global token block. Do not bulk-import upstream timing values or change UDS tokens. Tune only in the consuming project's theme when justified.
5. Preserve existing event semantics, focus order, accessible names, keyboard/touch controls and actual business state. Loading and success visuals must reflect actual work; never defer permissions, validation or data commits to animation callbacks.
6. Respect reduced motion; avoid unnecessary blur, bounce, overshoot, continuous shimmer, tilt, and large translations. Prefer interruption-safe transitions, stable layout and no mandatory waiting.
7. Check normal/reduced-motion modes, rapid reopen/reversal, navigation/unmount, keyboard/focus, loading/error/success, responsive behavior and performance on representative devices. Review diff and report what was tested. Document source recipe and revision when incorporating external code.

For the upstream agent, `transitions ds scan` is a review-first workflow; `transitions ds audit`, `transitions ds apply`, `transitions review` and `transitions apply` are available in the corresponding installed skills. Follow upstream confirmation steps and UDS scope restrictions. These are agent instructions, not shell commands.

## Update policy

Review upstream license, official install documentation, skill metadata and relevant changes before adopting a new revision. Record the revision and justification in UDS or consuming project documentation. Do not automatically track or import changes into production or rewrite tokens as part of an upgrade.
