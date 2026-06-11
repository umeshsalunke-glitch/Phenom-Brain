# Compliance Overlay (Phenom)

Every story that touches PII, candidate data, decisioning, retention, or
analytics MUST reference the relevant compliance regimes below. The story
skill will refuse to ship a story that touches these surfaces without
explicit compliance fields.

## Compliance map by region

| Geo | Active regimes | Notes |
|---|---|---|
| **US (federal)** | EEOC, OFCCP, ADA, ADEA, USCIS work-eligibility | OFCCP only for federal contractors; surface as policy toggle. |
| **US (state)** | CCPA/CPRA (CA), NYC AEDT, IL BIPA, CT/CO/VA privacy | NYC AEDT applies to automated employment decision tools. |
| **EU / UK** | GDPR (Art. 9 sensitive), UK GDPR, EU AI Act | EU AI Act classifies hiring tools as high-risk: transparency, human review, documentation. |
| **India** | DPDP 2023 | Consent-first, data fiduciary obligations, child consent. |
| **APAC** | APP (AU), PIPL (CN), PDPA (SG) | PIPL: cross-border transfer with security assessment. |
| **LATAM** | LGPD (BR), Ley 25.326 (AR) | Data subject rights similar to GDPR. |
| **Global** | SOC2 Type II, ISO 27001 | Always in scope. |

## What every story must answer

When a story touches **any** PII / candidate data / automated decisioning /
analytics / retention:

1. **Geos in scope** — which regions does this story affect?
2. **Lawful basis** — consent, contract, legitimate interest, legal obligation?
3. **Consent capture** — where & how is consent surfaced (Form Builder?
   Career Site banner? JAF step?), and how is it logged?
4. **PII categories** — name, email, phone, government ID, demographic,
   sensitive (race / ethnicity / health / religion / biometric)?
5. **PII handling** — collection point, storage geo, encryption, access
   control, retention period, redaction strategy.
6. **Automated decisioning** — is Phenom AI making or assisting a decision?
   If yes: human-in-the-loop, explainability, opt-out, audit log.
7. **Audit trail** — what events are logged for compliance auditability?
8. **Data subject rights** — access, rectification, erasure, portability,
   objection — which endpoints/UI?

## Phenom-specific compliance reflexes (use these defaults)

- **Sensitive PII (race / ethnicity / disability / veteran status) must be
  collected separately from screening data**, with an explicit purpose
  statement, and must not influence Fit Score.
- **Cross-border transfer**: EU candidate data does NOT leave EU storage unless
  a Standard Contractual Clause flag is set per tenant.
- **AEDT (NYC)**: if Phenom AI ranks candidates in a NYC hiring decision, a
  bias audit must be available and surfaced; candidates must be notified.
- **Right to Erasure**: any new PII surface needs an erasure path within 30
  days (GDPR) and within 30 days (DPDP).
- **Retention**: candidate-not-hired data retention default = 24 months;
  per-tenant override allowed; explicit data minimization preferred.
- **Recruiter visibility**: only the recruiter on a req can see protected
  fields; demographic data masked from hiring manager by default.
