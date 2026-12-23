# Security, privacy and integrity by design

**Mandatory for all projects, proportionate to exposure and data sensitivity.** This is an independent UDS baseline, anchored in [OWASP ASVS 5.0](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/projects/top-ten), [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org/) and [NIST SSDF](https://csrc.nist.gov/Projects/ssdf). It is not a certification, exhaustive threat catalog or substitute for expert review. Use ASVS requirements for detailed verification; check current vendor advisories and supported versions.

## Security design before coding
1. Identify assets: user data, credentials, files, private journals, payments, AI context, admin features, backups, and availability.
2. Draw trust boundaries: browser/mobile client, public API, authentication service, backend workers, database/storage, external APIs, model/tool calls, deployment and logs.
3. Identify who may read, modify, share, export or delete each asset. Record data destinations, retention, ownership and revocation. Treat clients and model outputs as untrusted.
4. Classify exposure: **local-only** (still protect local secrets, imports, plugins and loopback); **public/read-only** (hosting, dependencies, forms/analytics if used); **authenticated/data-bearing** (full relevant controls, ASVS verification); **high sensitivity/high impact** (additional independent review, abuse testing, incident/recovery exercises, stronger authentication). Reassess when adding external integrations, accounts, money, personal data or agent permissions.
5. Define security requirements, abuse cases and evidence before implementation. Prefer managed, supported authentication and infrastructure; do not invent cryptography.
6. Apply secure defaults and least privilege. Treat unresolved material security failures as release blockers. Mark genuinely irrelevant controls N/A with rationale.

## Non-negotiable controls
### Identity, sessions and access
- **S01** Authenticate using vetted libraries/providers; store passwords only with approved adaptive hashing via provider/library. Encourage passkeys/MFA, require stronger admin/high-risk authentication; allow password managers.
- **S02** Authorize every backend operation and resource (object, field, tenant, function). Deny by default; verify actor, action and resource. Hiding UI, route middleware, CORS and unpredictable IDs are not authorization.
- **S03** Enforce tenant isolation in data access and storage policies. Separate public vs private data; test anonymous, user A, user B and admin roles, including list/search/export and indirect access.
- **S04** Protect sessions: TLS, secure/HttpOnly cookies where appropriate, appropriate SameSite and CSRF defenses, session rotation after login/privilege changes, secure expiration/logout/revocation. Native: OS secure storage. Avoid exposing tokens in URLs, telemetry, unsafe client storage or logs.
- **S05** Validate identity tokens with trusted issuer, signature, algorithm, audience, expiry and intended use; maintain key rotation and revocation plan. Avoid weak/shared secrets; do not rely on decoded claims alone.
- **S06** Apply account recovery, verification and linking securely. Verify ownership, require reauthentication for sensitive changes, issue short-lived single-use recovery tokens, avoid account enumeration and reset-message leakage.

### Server, data and transactions
- **S07** Treat network inputs as untrusted; validate type, format, bounds, request size and permitted fields server-side. Use parameterized queries; avoid dynamic commands, unsafe deserialization and arbitrary file paths.
- **S08** Escape untrusted output according to context; sanitize permitted rich text and generated markup, avoid unsafe DOM methods and dynamic code evaluation. Deploy an appropriate CSP as defense in depth, testing integrations.
- **S09** Enforce authorization and invariants for business logic server-side: totals, prices, entitlements, workflow transitions, quotas, ownership and limits. Never accept a client-provided role, amount or identity as authoritative.
- **S10** Protect concurrency and retries: transactions, uniqueness constraints, atomic updates and scoped idempotency for high-impact mutations. Reconcile failures before reporting success.
- **S11** Restrict URL fetches, redirects, imports and file access. Prefer narrow allowlists and safe libraries; apply network egress restrictions, validate resolved destinations and redirects, block access to internal/metadata services unless explicitly required. Use scoped file handles, safe extraction, file type/size limits, quarantine or scanning as appropriate; never execute uploads.
- **S12** Separate secrets from frontend/build output and repositories; use server-side secret stores with scoped credentials, rotate compromised material and audit usage. A public client identifier is not a privileged API key.
- **S13** Protect confidentiality with TLS and suitable storage encryption/key management. Minimize fields returned and collected, isolate export and delete operations, and define retention/backup behavior. Do not include sensitive user data in URLs, caches, crash reports or logs.
- **S14** Rate-limit expensive and sensitive functions by appropriate account, IP/device and operation signals with budgets, retry rules and monitoring. Prevent abuse of sign-in, reset, OTP, SMS, AI, uploads, exports and third-party quotas; avoid denial of service to legitimate users.

### Frontend, hosting and supply chain
- **S15** Use appropriate production security headers: CSP (including frame-ancestors), HSTS on correctly configured HTTPS sites, nosniff, referrer and permissions policies as appropriate; test rather than blindly copy. Restrict CORS to the intended origins/methods; it is not an access-control replacement.
- **S16** Serve only intended artifacts. No .git, .env, backups, DB dumps, private build metadata or debug endpoints. Source maps require a deliberate decision; do not rely on their absence for secrecy. Configure production errors without sensitive details.
- **S17** Keep dependencies, runtimes, operating systems and frameworks supported and patched. Review exact packages, lockfiles, registries, install scripts, provenance and licenses; minimize third-party scripts. Check official advisories, automate dependency and secret scanning, triage findings and verify remediation.
- **S18** Separate dev/staging/prod credentials and data; least-privilege CI/deploy identities, protected refs and review, audited changes, MFA, safe environment configuration. Deploy with reproducible builds and rollback, not manual secret edits.
- **S19** Restrict database/storage networking and roles; avoid public admin consoles, default credentials or broad grants. Audit domains/DNS and decommission unused resources. Log relevant access and abuse events without sensitive contents.
- **S20** Have a response plan: responsible owner, alert triage, revocation/rotation, containment, backup/restore and recovery. Test restore using protected test data. Document how users can report security issues.

### AI and automation
- **S21** Treat prompts, retrieved documents, webpages, uploads, tools and model outputs as untrusted. Separate instruction/data as much as possible; never make a prompt the sole security boundary.
- **S22** Enforce tool permissions and resource access in deterministic server code; scope credentials, tools and egress. Validate model-generated arguments and outputs. Require explicit user authorization for consequential external actions; use preview/confirmation, audit and rollback where suitable.
- **S23** Prevent cross-user retrieval and memory leakage; apply identity/tenant filters at query and storage boundaries. Keep secrets out of prompts; minimize context and document storage, model provider, network destination and retention.
- **S24** Design reliable model-unavailable and timeout behavior. Bound tokens, runtime, tools, tool calls, spending, recursion and uploads. Never report a tool action succeeded without verified result.
- **S25** Test malicious instructions embedded in ordinary input/document fixtures, unauthorized tool requests, cross-account retrieval and malformed output in owned test environments. No automatic execution of generated code or external commands without sandboxing and explicit authorized scope.

## User-facing security UX
- Explain data and permissions in context using plain language; do not make users understand infrastructure to complete tasks.
- Clear settings for session/device management, account recovery and data sharing/export/deletion, where relevant.
- Design confirmation for irreversible/high-impact actions; show scope and consequences. Use genuine undo for reversible ones.
- Avoid exposing whether another account exists via login/recovery messages; give legitimate users useful recovery without leaking identity.
- Use explicit status for security-relevant failures; distinguish rejected, pending and confirmed. Avoid displaying technical errors or secrets.
- Never trade privacy, accessibility or secure authorization for frictionless design. Use passkeys/native secure autofill and sensible session lifetimes rather than unnecessary repeated prompts. Local AI can reduce remote exposure but does not remove local access, injection or data-handling risks.

## Verification and release
Run tests only on owned/authorized systems with synthetic or protected data. Record actual pass/fail/N/A; no claims based on presence of UI or library alone.
- Negative authorization matrix: unauthenticated, wrong tenant/object, insufficient role, expired/revoked session, authorized.
- Check database/storage grants and deployed network restrictions from each role; verify anonymous access to private data fails.
- Test invalid/missing/oversized inputs and malformed output; inspect security headers, build contents and logs.
- Test duplicate submissions, concurrent operations, interrupted requests, retry/recovery and server-authoritative business values.
- Review current dependencies/lockfile, secret scans, static scans and relevant deployment configuration. Add automated checks for recurring regressions.
- Verify account recovery, linking, session termination, rate limits, AI constraints and user privacy settings as applicable.
- Confirm backup and restore and operational alert ownership for data-bearing services.
- Log open risks, severity, owner, mitigation and planned resolution. Block release for material unauthorized access, exposed credentials, unsafe execution, high-impact integrity failures or known exploitable critical/high security risks. Assess other findings against exposure; not every scanner warning is an automatic critical defect.
- For internet-facing/authenticated/high-impact apps, add suitable ASVS requirement mapping and independent review proportional to risk. A checklist alone cannot certify an application.
