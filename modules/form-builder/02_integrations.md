# Form Builder — Integration Map

Every Form Builder change has integration touchpoints. Stories MUST list
relevant integrations explicitly.

## ATS (write on submit)

| ATS | Auth | Mode | Common pitfalls |
|---|---|---|---|
| **Workday Recruiting** | OAuth2 + per-tenant client | REST + WSDL | Mid-tenant rate limit (~600 req/min); custom field IDs vary per tenant. |
| **SAP SuccessFactors Recruiting** | OAuth2 SAML | OData | Picklist value drift; localized labels in payload. |
| **Greenhouse** | API key | REST | Stage-gated webhook ordering; idempotency keys mandatory. |
| **Oracle Recruiting Cloud** | OAuth2 | REST | Custom field "DFF" mapping; flexfield validation. |
| **iCIMS** | API key | REST | Strict field type coercion; nullable booleans. |

**Rule:** any new candidate-facing field that must reach the ATS requires:
- HRIT field-map update
- Per-ATS adapter version bump (semver)
- Backward-compat for any in-flight applications
- Rate-limit + retry with exponential backoff
- Idempotency key on submit

## HRIS (read for pre-fill, write for employee forms)

- **Workday HCM**, **SAP SuccessFactors HCM**, **Oracle HCM Cloud**.
- Pre-fill uses tokenized read; PII not stored in form-builder DB.
- Write only for Employee Experience flows (internal mobility).

## Phenom-internal services

| Service | Direction | What |
|---|---|---|
| **Phenom AI Core** | read | Fit Score request post-submit; Resume parse / classify. |
| **CMS** | read | Localized copy keys, brand assets. |
| **Conversational Assistant** | bi-directional | Chatbot can fill form fields; form can trigger chatbot guidance. |
| **Audit Service** | write | Per-submission audit log. |
| **Analytics Pipeline** | write | Field-level events (interaction, valid/invalid, drop). |
| **Consent Service** | bi-directional | Consent toggles persist here; reads policy by geo. |
| **Notification Service** | write | Triggers post-submit emails / SMS. |

## Calendar / scheduling

- **Microsoft 365**, **Google Workspace** — relevant when a form triggers an
  interview-scheduling chain.

## Identity

- SSO via **SAML / OIDC** for Admin and Recruiter personas.
- Candidate identity via passwordless email/OTP, social login (LinkedIn,
  Google), or wallet (in pilot).

## Common integration failure modes (mention in NFRs)

1. Submit succeeds in Phenom but ATS write fails → orphaned candidate
   record. Mitigation: outbox pattern + reconciliation job.
2. Slow ATS rate-limit → candidate sees success but ATS sync lags. Mitigation:
   user-visible "we received it" + async ATS sync.
3. Field-map drift after Admin renames a field → ATS write 400s. Mitigation:
   schema-version pinning + deprecation warning in Admin UI.
