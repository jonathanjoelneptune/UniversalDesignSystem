# Source references and attribution

This repository **summarizes and adapts principles**, not Apple's copyrighted prose, UI kit assets or protected design files. All example CSS and values are UDS-authored heuristics. Links are maintained for verification; official guidance can evolve.

## Apple (official)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) — foundations, patterns, components and inputs.
- [Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles/) — purpose, agency, responsibility, familiarity, flexibility, simplicity, craft, delight.
- [Principles of great design (WWDC26)](https://developer.apple.com/videos/play/wwdc2026/250/) — decisions and tradeoffs.
- [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) — adaptive platform layouts.
- [Typography](https://developer.apple.com/design/human-interface-guidelines/typography) — hierarchy, scalable type and readability.
- [Motion](https://developer.apple.com/design/human-interface-guidelines/motion) — purposeful motion.
- [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) — inclusive design.
- [Materials](https://developer.apple.com/design/human-interface-guidelines/materials) — use of interface materials, including Liquid Glass.
- [Apple Design Resources](https://developer.apple.com/design/resources/) — platform assets; check license terms.
- [SwiftUI](https://developer.apple.com/documentation/swiftui) — native implementation reference.

## Other normative / implementation references
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) — normative web accessibility guidelines.
- [WAI ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) — widget interaction and keyboard patterns.
- [MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) — semantic HTML.
- [web.dev Core Web Vitals](https://web.dev/articles/vitals) — web performance metrics.
- [Material Design](https://m3.material.io/) — Android/platform component conventions.

## Interpretation boundary
**Source says:** purpose, clarity, familiarity, adaptive layouts, motion and accessibility matter. **UDS proposes:** specific spacing scales, default radii, durations, structure, release gates and code conventions. Never describe UDS defaults as mandatory Apple guidelines.

## Security sources
- [OWASP ASVS 5.0](https://asvs.owasp.org/) — detailed application security requirements and verification; use for selected risk-appropriate requirements.
- [OWASP Top 10 (2025)](https://owasp.org/projects/top-ten) — awareness of major web risks, not a complete release checklist.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) and [secure application development](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Application_Development_Cheat_Sheet.html) — practical controls.
- [OWASP LLM prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) — defensive AI integration.
- [OWASP SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html), [CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).
- [NIST SSDF](https://csrc.nist.gov/Projects/ssdf) — secure development lifecycle.
- [Next.js authentication](https://nextjs.org/docs/pages/guides/authentication), [historical middleware vulnerability advisory](https://github.com/advisories/GHSA-f82v-jwr5-mffw) — patch regularly and authorize at data/service boundaries.
- [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security) and [storage access control](https://supabase.com/docs/guides/storage/security/access-control) — platform-specific isolation and file authorization.

## User-supplied idea sources (December 2026)
- [TikTok interface tips](https://www.tiktok.com/t/ZT539UYEA/)
- [TikTok security topics](https://www.tiktok.com/t/ZPFQsEEkE/)

The two supplied screenshots were used as topic lists. Full video contents were not independently reviewed. Each topic was reinterpreted as a conditional defensive or design practice, and security requirements were grounded in the authoritative sources above. UDS's anti-pattern catalog is an editorial review aid, not a scientifically validated AI-authorship detector. HIG-aligned principles and mandatory security/accessibility constraints take precedence over optional ideas.

## External motion skill (optional)
- [Transitions.dev skills](https://transitions.dev/skill), [installation](https://transitions.dev/detail.html?doc=installation-agent), [official source](https://github.com/Jakubantalik/transitions.dev), [license](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/LICENSE), and [terms](https://transitions.dev/terms.html).
- [UDS integration](../skills/transitions-dev/README.md) records the reviewed revision, per-project installation procedure, usage limits and decision order. This is an independent implementation reference, not an official Apple resource or permission to redistribute the library.
