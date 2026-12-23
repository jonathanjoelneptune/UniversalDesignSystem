# Motion and feedback

Motion should communicate cause, continuity, hierarchy or completion. It must not interrupt the task or hide errors.

## Rules
- MUST honor reduced-motion preferences on every platform.
- MUST make all functions understandable without animation.
- MUST avoid flashes, perpetual decorative movement and motion that triggers discomfort.
- MUST avoid changing layout unexpectedly; prefer transform/opacity for nonessential effects.
- SHOULD keep transitions short and consistent, then measure actual perceived speed.
- SHOULD allow cancel/interruption and avoid queuing gestures behind animations.
- SHOULD animate the affected object, not the whole screen, when communicating local change.
- MAY use spring-like motion for direct manipulation if it remains controllable.

## UDS timing starting points (not Apple specifications)
| Class | Suggested duration |
|---|---|
| Press/hover affordance | 80–150ms |
| Small reveal/state change | 120–220ms |
| Panel/screen transition | 180–320ms |
| Complex spatial transition | Only as long as needed to preserve understanding |

Use ease-out for entry, ease-in for exit and matching spatial origins for continuity. These are heuristics, not universal animation laws.

## CSS example
```css
.interactive {
  transition: transform var(--motion-fast) ease-out, opacity var(--motion-fast) ease-out;
}
.interactive:active { transform: scale(.985); }
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```
Apply reduced-motion policy deliberately; avoid globally disabling essential progress signals without providing static equivalents.

## Acceptance questions
Can users tell what changed? Does motion match input? Can someone complete tasks with it disabled? Does a slow device still respond? Are animations stable under rapid repeated interaction?

## Transitions.dev integration

Use the [approved external motion skill integration](../skills/transitions-dev/README.md) as an optional implementation resource for web components. For native platforms prefer platform motion APIs and conventions. UDS security/accessibility requirements and HIG-aligned philosophy take precedence; the selected recipe is a starting point, not a requirement.

### Motion selection and token mapping

| Interaction | UDS treatment |
|---|---|
| Press, hover, selection | Brief local feedback, touch/keyboard equivalent; focus ring immediate and visible |
| Menu, dialog, popover | Motion from meaningful origin, fast dismissal, focus management; don't delay dismissal unnecessarily |
| Sheet, screen, navigation | Preserve perceived spatial relationship, back and gesture alternatives |
| Loading, progress, completion | Stable dimensions; communicate actual state; never animate unverified success |
| List changes and values | Preserve identity/scroll and reading order; avoid excessive emphasis for frequent changes |
| Error | Persistent readable message and recovery; optional short feedback, no motion-only signal |

Existing UDS durations remain authoritative defaults. Adapt recipe-specific values to the intent and current project's tokens instead of importing upstream root variables wholesale. Where a contextual exception is necessary, document the reason and verify the resulting behavior. Prefer transform/opacity for visual motion; use layout animation selectively when content must actually reflow.

### Motion-specific acceptance

- Test entry, exit, reversal, rapid repeat, navigation/unmount, cancellation and error paths. A stale animation must never overwrite a newer state.
- Preserve focus, reading order and accessible names; use static equivalents with reduced motion, including progress and status.
- Avoid clashing or overlapping motion, distracting loops, unnecessary blur/overshoot and layout shifts. Measure applicable performance or record representative device checks.
- Do not use animation completion as authorization, a transaction commit, or the sole indicator that work finished.
