# Interaction patterns and content design

## Task flow
Map **entry → orientation → action → feedback → recovery**. Identify user intent, prevent unnecessary steps and design an explicit completion state. Keep state while navigating when users reasonably expect it.

## Progressive disclosure
Surface the default path and essential consequences. Place specialist controls under clear, discoverable labels. Never hide basic navigation or critical configuration solely for aesthetic minimalism.

## Forms
- Ask only for necessary data; group logically; mark optional vs required clearly.
- Use correct input types, labels, autofill, examples and field constraints.
- Explain validation errors in plain language and provide a path to correction; focus the first error on submit where appropriate.
- Preserve entered values on errors, back/forward and recoverable interruptions.
- Avoid disabling submit without explaining why. Show current operation and prevent duplicates.
- For multistep forms, show progress and preserve prior steps; confirm irreversible submissions.

## Search and filters
- Match user vocabulary and tolerate reasonable mistakes.
- Expose active filters, result counts if meaningful, clear-all and no-results recovery.
- Debounce network requests where appropriate, cancel stale results and avoid race-condition flicker.
- Don't hide applied filters in an inaccessible drawer without any indication.

## Feedback
- Prefer immediate local feedback; use optimistic updates only when rollback is safe.
- Use inline confirmations for frequent tasks; reserve dialogs for destructive/irreversible operations.
- For long-running work, show a truthful status and options to cancel/leave/retry when supported.
- Error message pattern: what failed + likely impact + concrete recovery step; don't invent causes.

## User trust
- Ask before accessing sensitive data or making external changes.
- Explain meaningful data destinations and privacy behaviors without exposing raw implementation details unnecessarily.
- Avoid dark patterns, pre-checked consent and deceptive urgency.
- Default to nondestructive paths; clearly distinguish delete, archive, remove access and reset.

## Keyboard / touch
- All interactions must work without hover.
- Interactive items need a sensible focus order and strong visible focus.
- Don't require precise gestures; provide accessible alternatives to drag, long-press and swipe-only actions.
- Support platform back and Escape behavior where users expect them.

## Content rules
Lead with verbs on action labels; use concise headings; put essential information first. Make destructive warnings specific about what will be removed and what cannot be undone. Use friendly but neutral tone. Avoid jargon and blame.
