# Security risk catalog: 20 screenshot topics + additional coverage

Source: the user's supplied TikTok screenshot listing 20 risks. The labels below are interpreted as defensive review prompts; they are not exploit instructions. Some are framework-specific or historical rather than universal. See [security baseline](SECURITY_BY_DESIGN.md) for mandatory architecture and evidence, and [references](REFERENCES.md) for authoritative sources.

| # | Topic | Defensive design and acceptance check |
|---|---|---|
| 1 | Next.js header / middleware bypass | Keep Next.js patched, follow its security advisories (e.g. historical middleware authorization issue), and enforce authorization at route/data/service boundaries. Verify denied requests cannot reach protected resources regardless of routing layer. Hiding headers alone is not security. |
| 2 | Exposed .git folder | Publish only intended build artifacts; exclude repository metadata, environment files and backups. Inspect deployed artifact and verify private metadata is inaccessible. If credentials were exposed, revoke/rotate and assess incident impact. |
| 3 | Supabase Storage | Private buckets for private data; object-level RLS and least-privilege grants; server-only elevated keys; scoped short-lived signed URLs as needed. Test anonymous and different users' operations. |
| 4 | Client-supplied prices | Compute price, tax, currency, discount and entitlement on trusted server data and verify provider events. Test unexpected client values and item changes. |
| 5 | Credential stuffing | Vetted auth, breached-password screening where supported, MFA/passkeys, layered rate limits, suspicious-login detection and recovery. Test throttles and accessibility of recovery. |
| 6 | Open database | Restrict network access and credentials, grants/roles/RLS as appropriate; test authorization by role, not just UI. No public admin access or privileged frontend keys. |
| 7 | Compromised third-party scripts (Polyfill.io example) | Remove unnecessary external scripts; review origin/provenance, pin supported versions, adopt CSP and integrity checks where suitable; verify deployed script inventory. No third-party trust solely by familiar domain. |
| 8 | SMS pumping | Guard OTP resend and verification with rate limits, quotas, geographic/business rules and provider fraud controls; alert on unusual spend; preserve accessible alternative. |
| 9 | Prompt injection | Treat model input/retrieved content as untrusted; backend permission checks, constrained tools, validated outputs, approval and budgets. Test untrusted document instructions cannot bypass permissions. |
| 10 | Weak JWT secret | Use vetted token verification with strong keys and rotation, supported algorithms and correct claims; verify expired, wrong audience and invalid tokens are rejected. |
| 11 | Race conditions | Use transactions, atomic constraints, consistent state machines and scoped idempotency. Verify concurrent/retried requests cannot double-charge, duplicate or bypass quota. |
| 12 | Account pre-hijacking | Verify email/identity before linking, use secure provider identity identifiers and reauthentication; resolve pending accounts securely. Test registration, verification, SSO linking and recovery transitions. |
| 13 | Subdomain takeover | Maintain DNS/hosting inventory; remove dangling records when decommissioning and verify ownership; audit abandoned service bindings periodically. |
| 14 | SSRF | Restrict server fetch destinations, resolve/validate network targets and redirects, isolate egress, block internal/private/metadata access unless intentionally scoped. Test authorized fetches and denied destinations. |
| 15 | Path traversal | Use controlled storage IDs, server-selected paths and canonical containment checks, avoiding unsafe extraction/user-controlled paths. Test file operations cannot leave authorized storage. |
| 16 | Password reset poisoning | Generate links from trusted configured origins; validate redirect allowlists; use short-lived single-use tokens and protect reset endpoints. Test recovery links and expired/used tokens. |
| 17 | Public source maps | Make an explicit policy; restrict private maps to authorized error-monitoring workflows when needed. Inspect production assets for secrets; hiding source maps is not an authorization or secrecy control. |
| 18 | Clickjacking | Restrict framing with CSP frame-ancestors (and appropriate legacy protection if needed); permit only intentionally trusted embeds. Verify allowed/denied framing. |
| 19 | Open redirect | Use validated relative paths or strict destination allowlists, especially post-login; parse destinations robustly. Verify unapproved redirects are rejected. |
| 20 | User enumeration | Return consistent outward-facing auth/recovery behavior where practical; throttle and monitor abuse; avoid revealing email/account existence unnecessarily. Test response behavior and legitimate recovery. |

## Additional baseline risks not called out in the screenshot
| Risk | Review requirement |
|---|---|
| Broken object/function/field-level authorization | Deny-by-default ownership, tenant, role and field checks; test across users, APIs, search, exports, file links. |
| SQL/NoSQL/command injection | Parameterized APIs, validated structured inputs, no untrusted executable commands. |
| XSS and unsafe Markdown/generated HTML | Output encoding, robust sanitization, safe rendering and CSP. |
| CSRF | Appropriate anti-CSRF tokens/origin checks for cookie-authenticated state changes; SameSite as defense in depth. |
| CORS misconfiguration | Restrictive configuration; never treat CORS as backend authorization. |
| Leaked API keys, tokens or private data | Secret scanning, server-only keys, scoped access, no secrets in frontend/logs/URLs, rotation procedure. |
| Session fixation, theft and insecure storage | Session rotation, expiration, revocation, secure cookies/platform key stores and transport. |
| Insecure uploads, unsafe parsing or deserialization | File constraints, private quarantine/scanning where relevant, safe parsing, no execution and limited resources. |
| Cache leaks and cross-tenant responses | Explicit cache policy, account-scoped keys, private/no-store where necessary, auth-change invalidation. |
| Weak cryptography and insecure transport | Supported protocols/libraries, vetted key management, TLS and safe configuration. |
| Webhook spoofing or replay | Verify provider signatures and replay protections; idempotent processing, server verification and authentication. |
| Mass assignment and unintended fields | Allowlisted update fields; don't trust client roles, tenant IDs, balances or entitlements. |
| Dependency and build compromise | Lockfiles, provenance, approved packages, scans, protected CI identities, reviewed updates. |
| Denial of service, resource/cost abuse | Quotas, bounded inputs/compute, concurrency limits, monitoring and recovery. |
| Uncontrolled AI tools and sensitive retrieval | Scoped tool grants, server validation, tenant filters, bounded work, human approval and tested failure paths. |
| Security misconfiguration and debug exposure | Least privilege, environment isolation, secret-free artifacts, safe errors, regular configuration audit. |
| Logging and alerting gaps | Audit high-impact events, alert owners and protect diagnostic data. |
| Backup or deletion failures | Tested restore, access-controlled backups, retention/deletion plan and incident process. |
| Privacy and deceptive permission patterns | Minimize collection, clear data destinations/consent, revocation and truthful disclosures. |

These controls apply based on threat model, not popularity. For full requirements use ASVS and relevant native/API guidance; do not rely on a viral list or claim an app is secure merely because every row is marked.
