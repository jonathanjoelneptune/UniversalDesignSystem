# AI-generated design anti-patterns and craft review

These are review heuristics for all interfaces, regardless of who or what built them. They are **not reliable evidence of AI authorship**. The objective is a distinctive, usable product, not concealing AI involvement or removing accurate AI disclosures. Apple HIG principles, accessibility, security and platform conventions govern decisions. Never replace one generic style with another.

## Visual and composition review
| ID | Common symptom | Better practice |
|---|---|---|
| A01 | Purple/blue gradients as the default identity | Derive color and material from the product's purpose and brand; reserve gradients for a reason. |
| A02 | Glow, neon outlines, glass or blur everywhere | Use restrained surfaces; verify readability, performance and contrast with actual background content. |
| A03 | Every section is a rounded, bordered card | Make content hierarchy and grouping determine surfaces; use lists, whitespace and flat sections where appropriate. |
| A04 | Nested cards and repeated framing | Remove redundant containers; establish one meaningful visual boundary. |
| A05 | Generic three-column feature grids everywhere | Choose layouts for the actual information and task; compare related items directly. |
| A06 | Arbitrary bento grids | Use asymmetric layouts only when content hierarchy warrants them. |
| A07 | Giant hero for an everyday utility or internal tool | Bring the task and essential data into view immediately. |
| A08 | Huge titles with very little useful content | Scale display type to context; prioritize visible task content. |
| A09 | Every heading centered | Align by reading order and content; center only when it serves composition. |
| A10 | Too many font weights, sizes or families | Build a semantic typographic hierarchy; use consistent text roles. |
| A11 | Tiny, low-contrast secondary text | Make important supporting information legible and meet contrast requirements. |
| A12 | Random spacing, orphan elements, uneven gutters | Use spacing tokens and optical alignment; group related items more tightly. |
| A13 | Pill shapes on every label, field and button | Use geometry to signal component type and interaction; pills are useful selectively. |
| A14 | Unnecessary badges, numbered sections or decorative labels | Remove unless they convey a status, category, sequence or decision. |
| A15 | Excessive shadows or heavy dividers | Communicate depth only where it helps; avoid shadows on every container. |
| A16 | Mixed icon families, mismatched stroke, or emoji as default UI | Use consistent, meaningful, licensed symbols; label ambiguous actions. |
| A17 | Sparkles, robot icons and generic “AI” symbols on unrelated features | Represent the actual function. Disclose AI use where relevant. |
| A18 | Placeholder/stock imagery without contextual value | Use authentic, product-specific art or data; remove decorative images that add no value. |
| A19 | Contrived gradient blobs and patterned backgrounds | Prioritize content; keep ornamental effects purposeful and accessible. |
| A20 | Identical visuals on mobile and desktop | Respect context, content constraints, native navigation, input and safe areas. |
| A21 | All actions look equally primary | Emphasize the main action per region, reduce secondary emphasis, and preserve critical visibility. |
| A22 | Generic enterprise dashboard applied to a personal or creative tool | Design for the job; a journal, music tool and analytics platform need different rhythms. |

## Content, identity and information architecture
| ID | Symptom | Better practice |
|---|---|---|
| A23 | Marketing slogans such as “Unlock your potential” with no information | Use specific benefits and task-oriented labels. |
| A24 | Repeating the headline in subtitles, cards or explanatory copy | Include words only when they inform or guide action. |
| A25 | Excessive eyebrow headings, invented taglines, filler callouts | Remove; retain necessary context and labels. |
| A26 | Generic or AI-sounding filler, repetitive superlatives, buzzwords | Use natural, concrete language in a consistent product voice. |
| A27 | Fake testimonials, ratings, activity, metrics or partner logos | Use real verified data, label demos clearly, omit unsupported claims. |
| A28 | Dashboard metrics that do not help decisions | Define what each measure means and why someone needs it. |
| A29 | Redundant navigation or labels across header/sidebar/tabs | Establish information architecture and a predictable back path. |
| A30 | Generic onboarding every time a screen opens | Offer contextual, optional onboarding; respect returning users. |
| A31 | Overexplaining internal models, pipelines and implementation detail | Explain user-relevant behavior, data use and outcomes; put diagnostics in appropriate settings. Never hide material privacy or consent facts. |
| A32 | Generic design voice across unrelated products | Define audience, mood, content type and intentional visual signatures in a project brief. |

## Interaction, states and engineering craft
| ID | Symptom | Better practice |
|---|---|---|
| A33 | Visually impressive prototype with dead controls | Wire every action to a real function; remove unsupported or clearly mark future capabilities. |
| A34 | Hard-coded placeholder data in production | Connect real data and test genuine loading, empty, permission and failure cases. |
| A35 | Only happy-path designs | Include slow, offline, partial data, errors, invalid input, retry and recovery. |
| A36 | Loading spinner blocks everything or flickers | Keep stable layout and usable content; choose contextual progress. |
| A37 | Abrupt content shifts, jumping layouts, unstable scroll | Preserve context, reserve media dimensions, cancel stale updates. |
| A38 | Arbitrary animation, entrance effects on every item | Use motion to communicate change; respect reduced motion and interaction speed. |
| A39 | Buttons change size when loading or labels change | Keep stable layout, prevent duplicate actions, announce status. |
| A40 | Mobile layout merely shrinks desktop | Reflow content, use appropriate targets, drawers and touch alternatives. |
| A41 | Hover-only controls or unexplained icons | Provide visible affordances and keyboard/touch equivalents. |
| A42 | Inconsistent component states across screens | Reuse semantic components and tokens; verify complete state matrices. |
| A43 | Unnecessary modal chains, surprise redirects or lost drafts | Preserve user context, offer back/cancel, confirm high-cost actions appropriately. |
| A44 | Every successful action triggers a toast | Choose inline feedback; use announcements and actionable undo selectively. |
| A45 | Repeated requests or excessive scripting make an interface sluggish | Profile real workloads, remove redundant queries, use cache boundaries thoughtfully. |
| A46 | Charts with no units, poor scale or meaningless decorative curves | Give real values, axes/units and accessible equivalent; choose visualization by question. |
| A47 | Dark mode merely inverts colors | Define semantic theme colors and verify actual contrast, images and focus. |
| A48 | Inconsistent language and formatting for dates, currency and numbers | Localize, use consistent formatting, distinguish timezone and units as needed. |
| A49 | Controls inaccessible at zoom, long translations or window resize | Test content growth, keyboard, assistive tech and supported viewports. |
| A50 | Hidden complexity exposed through raw stack traces or technical messages | Provide useful recovery in UI; keep sanitized diagnostics separate. |
| A51 | Security theater: locks/badges without actual controls | Verify authorization and privacy at the system boundary, not by appearance. |
| A52 | One giant AI-generated component or duplicate styles everywhere | Refactor only where beneficial; keep accessible primitives, domain logic and UI boundaries maintainable. |
| A53 | Attractive screen mockups but no real content extremes | Test minimum/maximum data, long strings, missing images, unusual locales and permissions. |
| A54 | No clear way to cancel, undo or recover | Build safe reversibility and honest feedback; do not promise undo for irreversible effects. |

## Review workflow
1. Establish the product's main task, unique visual personality and platform.
2. Inspect actual screens with realistic content, not only a clean mockup.
3. Map symptoms to the IDs above. Classify as blocker, functional defect, design inconsistency or optional refinement.
4. Preserve justified choices. A gradient, a card, a pill, a skeleton, or a glass material is not a defect by itself.
5. Fix clarity and reliability first, then consistency and craft. Avoid a whole-product rewrite for cosmetic fixes.
6. Compare visual evidence and behavior before/after, including mobile, theme, keyboard and failure states.

## Developer instruction
When asked to “de-AI” an app, audit the relevant screens against this catalog and the HIG-aligned rules. Show findings and rationale; implement the smallest coherent fixes in scope. Do not fabricate a design-authorship claim, sacrifice accessibility, strip meaningful disclosures, or blindly apply fashionable effects.
