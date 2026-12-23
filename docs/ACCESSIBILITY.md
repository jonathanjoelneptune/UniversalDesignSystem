# Accessibility baseline

Target **WCAG 2.2 AA** for web implementations and follow platform-specific accessibility APIs for native apps. These checks are a baseline; automated scanners alone do not certify conformance. Always verify latest normative text: https://www.w3.org/TR/WCAG22/.

## Mandatory acceptance criteria
- Semantic structure and correct accessible names/roles/states for interactive controls.
- Keyboard-only task completion, logical focus order, visible focus and no keyboard traps.
- Normal text contrast at least **4.5:1**, large text at least **3:1**, and meaningful UI components/graphics at least **3:1**, subject to WCAG exceptions.
- Text resizing/reflow with no loss of content or functionality. Test 200% text resize and 320 CSS px equivalent / 400% zoom where applicable to WCAG criteria.
- Pointer targets meet WCAG 2.2 AA minimum **24×24 CSS px** or its spacing/exception provisions; UDS recommends **44×44 CSS px** comfortable touch targets where practical (native platform guidance may vary).
- Do not use color, sound, location or motion alone to communicate meaning.
- Error identification, instructions and status announcements that work with assistive technologies.
- Accessible alternatives for drag-only or complex gestures where required.
- Respect reduced-motion, increased-contrast and text-size settings.
- Images: meaningful alt text or decorative exclusion; video captions and other media alternatives where required.
- Form controls: persistent programmatically associated labels; errors linked to inputs; autocomplete where relevant.

## Manual verification matrix
| Scenario | Check |
|---|---|
| Keyboard | Tab/Shift+Tab; Enter/Space; Escape; arrow-key patterns as appropriate |
| Screen reader | VoiceOver, TalkBack, NVDA or equivalent on supported platforms |
| Zoom | 200% text; narrow reflow/400% where applicable |
| Appearance | Light, dark, high contrast/forced colors if supported |
| Motion | Reduced motion on; no essential content lost |
| Touch | Target size, spacing, swipe alternatives |
| Errors | Invalid forms, failed request, blocked permissions and empty data |

## Engineering examples
Use `<button>` for actions, `<a href>` for navigation, `<label for>` / accessible names for fields, and `aria-live` only when necessary. Never add ARIA to replace existing native HTML semantics without a reason.

### Focus style
```css
:focus-visible { outline: 2px solid var(--color-focus); outline-offset: 3px; }
```
Verify outline contrast against adjacent surfaces and that sticky headers or overlays do not obscure focused controls.

### Validation
Combine automated axe/Lighthouse-like tooling with manual testing. Test real device/screen reader support and documented exceptions. File blockers for failures; do not silently waive accessibility requirements.
