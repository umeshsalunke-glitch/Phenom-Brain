# Form Builder — Constraints & Defaults

Hard product / platform constraints. Stories CANNOT violate these.

## Performance

- **First meaningful content** on the JAF first step: p95 ≤ 1.5s on 3G mobile.
- **Step transitions:** p95 ≤ 600ms.
- **File upload:** start within 1s on 3G; show progress; max 25MB per file.
- **Submit:** p95 ≤ 2.5s end-to-end (including ATS sync queue ack).
- **Analytics events:** ≤ 50ms p95 (non-blocking; client-side buffered).

## Resilience

- **Save & resume:** form draft persisted client + server within 200ms of any
  field interaction (debounced 500ms). Drafts honored across sessions for 14
  days, configurable per tenant.
- **Submit idempotency:** every submit carries an idempotency key. Server
  dedupes within 24h.
- **Outbox-to-ATS:** on submit, payload is committed to outbox; ATS sync
  happens asynchronously with retry (3 attempts, exponential backoff).

## Accessibility (mandatory)

- WCAG 2.2 AA across all candidate-facing forms.
- Keyboard navigation, focus management, ARIA live regions for validation.
- Screen reader announces step changes.
- Color contrast ≥ 4.5:1 for body text.
- No reliance on color alone for required-state.
- Tested with VoiceOver (iOS), TalkBack (Android), NVDA (Windows), JAWS.

## Localization

- 30+ locales supported. New locale = CMS copy keys + format rules.
- RTL (Arabic, Hebrew) — layout mirroring required for any new UI.
- Locale-aware: date format, phone format, address typeahead provider,
  name-order (first/last vs family/given).

## Privacy / Security

- PII is stored encrypted at rest (AES-256) and in transit (TLS 1.3+).
- **Sensitive PII** (race / ethnicity / health / religion / biometric / gov ID)
  goes to a separate envelope with extra access controls.
- Per-geo data residency: EU candidate data stays in EU storage; IN candidate
  data stays in IN storage (DPDP).
- PII access is logged and rate-limited; bulk exports require approval.
- Auto-redaction in support tooling (recruiter help view).

## Compliance defaults (apply unless story explicitly overrides)

- EEOC / OFCCP fields in US flows are surfaced under a separate consent banner
  with explicit purpose and opt-out.
- GDPR / DPDP consent banner appears on first PII-collecting step; consent
  state logged with timestamp, locale, IP.
- Sensitive PII is **never** sent to Phenom AI for Fit Score.
- Right-to-erasure honored within 30 days (GDPR & DPDP).

## Phenom AI usage

- Fit Score requested **after submit**, not during the form, to avoid bias
  during data entry.
- AI-generated suggestions (e.g. "you may also want to attach…") must be
  marked as suggestions and dismissable; must not gate progress.
- For NYC AEDT-relevant decisions, bias audit must be available; candidate
  notification surfaced.

## Tenancy

- Per-tenant brand theming via Phenom CMS tokens. No tenant should reference
  Phenom UI shell directly.
- Sub-tenant forms inherit parent unless overridden.
- Tenant-level rate limits apply (per-ATS, per-Phenom-AI).
