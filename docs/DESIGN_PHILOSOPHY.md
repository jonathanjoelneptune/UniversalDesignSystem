# Design philosophy

UDS draws from Apple's published principles (purpose, agency, responsibility, familiarity, flexibility, simplicity, craft, delight), general human-centered design, and accessibility standards. The guidance below is our interpretation, not Apple's rules copied verbatim.

## Eight principles, applied
1. **Purpose:** For each screen, name the user goal, decision and next action. Remove features that do not serve a validated task.
2. **Agency:** Keep users in control: reversible actions, clear permissions, understandable settings and no deceptive defaults.
3. **Responsibility:** Protect privacy; disclose AI behavior and data flows when relevant; handle failures without losing work.
4. **Familiarity:** Use platform conventions and recognizable affordances. Innovate in the experience, not in basic controls.
5. **Flexibility:** Support different abilities, devices, locales, themes, input methods and levels of expertise.
6. **Simplicity:** Reduce cognitive load. Progressive disclosure is good; hidden essential functions are not.
7. **Craft:** Details matter: loading, alignment, copy, performance, reliable state transitions, edge cases.
8. **Delight:** Let typography, responsiveness and purposeful feedback create pleasure. Avoid ornamental friction.

## Product questions (answer before mockups)
- Who uses this and in what context?
- What are the top three jobs and common failure cases?
- Which content and action must be visible immediately?
- What should novices understand without instruction?
- What do expert users need to do quickly?
- What can be undone? What requires confirmation?
- What private or sensitive information is shown or transmitted?
- How will the design degrade offline, on slow networks and on small screens?

## Decision tradeoffs
- **Clarity vs density:** Favor readable defaults; provide compact modes for expert workflows when validated.
- **Consistency vs individuality:** Use common interaction grammar, customize brand expression.
- **Delight vs speed:** Never delay primary task completion for animation.
- **Transparency vs simplicity:** Explain meaningful consequences without exposing unnecessary implementation plumbing.
- **Native vs shared:** Respect each platform's navigation, back behavior, input and accessibility patterns.
- **Visual polish vs robustness:** Fix state, semantics, speed and layout bugs before decorative treatment.

## Experience review
A strong product should feel calm but not sterile, capable but not crowded, distinctive but not confusing, and polished even when something goes wrong.
