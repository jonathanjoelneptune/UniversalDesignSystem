# Security review record (copy to consuming project)

- Project / change / commit:
- Owner and review date:
- Exposure: local-only / public read-only / authenticated / high sensitivity:
- Data classes, storage/retention and destinations:
- Trust boundaries and integrations:
- Roles and their permissions:
- Threats/abuse cases and risk level:

Record **PASS / FAIL / N/A (rationale) / NOT TESTED** and evidence. A material security risk or untested relevant critical control blocks production release until resolved or assessed through the project's formal security process.

| Control family | Status | Evidence / owner |
|---|---|---|
| S01–S06 identity, authorization, tenant isolation, sessions/recovery | | |
| S07–S11 input/output, business rules, concurrency, files/network | | |
| S12–S14 secrets, privacy, rate limits/cost | | |
| S15–S20 deployment, browser protections, supply chain, operations | | |
| S21–S25 AI/data/automation (if applicable) | | |
| Screenshot risk catalog applicable items plus additional risks | | |
| ASVS or platform-specific requirements selected | | |

## Required negative tests (where applicable)
- [ ] Anonymous and wrong-user/wrong-tenant access denied at API, DB and storage
- [ ] Unprivileged role cannot execute admin operation
- [ ] Expired/revoked session and invalid token denied
- [ ] Server rejects invalid input and client-controlled sensitive business values
- [ ] Retry and concurrency cannot duplicate high-impact effects
- [ ] Invalid file/network destinations, redirects and unexpected outputs rejected
- [ ] Recovery, linking, throttles, SMS/AI resource limits tested
- [ ] Deployed headers/artifacts, secrets and dependency checks reviewed
- [ ] Untrusted AI content cannot authorize actions or retrieve private data
- [ ] Backup/restore, revocation, log redaction and incident route verified

## Findings
| ID | Severity and exposure | Impact | Remediation | Owner | Evidence / status |
|---|---|---|---|---|---|
| | | | | | |

## Release decision
- Blockers:
- Accepted residual risks (rationale, owner, expiry):
- Tests actually run:
- Unverified requirements:
- Reviewer / date:
