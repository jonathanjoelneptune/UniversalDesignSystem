# Adopt UDS in a project

A universal system should provide common quality, not identical-looking applications.

## Project design brief (copy into the consuming repo)
```yaml
project: YOUR_PROJECT
audience: ""
top_user_jobs: []
supported_platforms: [web]
primary_navigation_pattern: ""
brand_personality: ["", ""]
primary_accent: ""
type_strategy: "system font or licensed alternative"
density: "comfortable"
themes: ["light", "dark"]
motion_character: "subtle"
must_keep_existing_patterns: []
accessibility_target: "WCAG 2.2 AA where applicable"
known_constraints: []
security_exposure: "local-only / public / authenticated / high sensitivity"
data_classes: []
trust_boundaries: []
security_review_owner: ""
```

## Integration steps
1. Audit UI routes/screens, patterns, existing tokens, device targets and major problems.
2. Document brand expression separately from universal interaction rules. Map trust boundaries and check the [security baseline](SECURITY_BY_DESIGN.md) before changing data, auth, APIs or integrations.
3. Map current values to semantic tokens, avoid a wholesale restyle.
4. Migrate one representative screen, including forms, navigation, loading and error.
5. Compare before/after on mobile and desktop, including keyboard and accessibility.
6. Extract reusable components only after real repetition appears.
7. Add pull request quality gate, applicable security review and anti-pattern audit; migrate further screens incrementally.

## Project personalities
- A reflective journaling product may use warm surfaces, illustration and more editorial typography.
- A dense knowledge exploration product may favor compact information views, relationship visualization and predictable inspectors.
- A playful music tool may deliberately use vivid artwork, tactile controls and richer (optional) animations.
All must share the same clarity, accessible feedback, responsive quality and recovery requirements.

## Exception log
Each deliberate deviation records: rule, rationale, user benefit, platform, risk, verification and owner. Accessibility and material security blockers require remediation, not arbitrary waivers.

## Avoid scope creep
Do not introduce a new component library, redesign unrelated screens or replace the project's branding during a UDS integration unless this is explicitly part of the user-approved task.
