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
