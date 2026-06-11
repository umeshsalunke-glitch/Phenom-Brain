# Module Brain — Form Builder

**Form Builder** is a horizontal capability inside Phenom that powers every
form a candidate or employee fills, across the platform. It is consumed by
multiple experience modules.

## Scope

Form Builder powers these surfaces:

| Surface | Module | Form types |
|---|---|---|
| JAF (apply flow) | Candidate Experience | Application form, screening questions, EEOC/OFCCP/diversity, work-eligibility, references. |
| Event registration | Candidate Experience | RSVP, dietary, accessibility needs. |
| Pre-screen | Recruiter Experience | Knockout, qualification, role-specific. |
| Internal mobility | Employee Experience | Internal apply, gig interest, mentor request. |
| Self-service profile | Candidate Experience | Update CV, preferences, consent. |
| Tenant admin config | HR / HRIT Experience | Tenant-level field libraries, validation rules. |

## Capabilities today

- Drag-and-drop builder (Admin persona).
- 30+ field types (text, number, date, dropdown, MCQ, file upload, esign,
  consent toggle, address-with-typeahead, locale-aware phone, etc.).
- Conditional logic (show/hide, require/optional, branch).
- Multi-step forms with progress bar; mobile-first responsive.
- Per-tenant brand theming (colors, logo, typography).
- Compliance-aware fields (EEOC/OFCCP/diversity surfaced under separate
  consent banner; GDPR/DPDP consent capture; sensitive PII flagging).
- Localization: copy via Phenom CMS; 30+ locales; RTL support.
- Integrations write: Workday Recruiting, SAP SF Recruiting, Greenhouse,
  Oracle Recruiting Cloud, iCIMS — on submit.
- Audit log per form submission (who, when, IP, locale, geo, consent state).

## Subforms (Real Feature — Shipped Q2 2026)

Source: [Confluence — Apply Subforms Feature](https://phenompeople.atlassian.net/wiki/spaces/PIE/pages/57561088070)
Last synced: 2026-06-10

Subforms are **reusable, independently-versioned form sections** (e.g. work history, education) that are conditionally loaded inside a parent apply form at runtime.

| Term | Meaning |
|------|---------|
| Subform draft | Work-in-progress (`subformDrafts` table). Not visible to applicants. |
| Published subform | Live artifact (`subforms`) with per-environment JSON (dev → qa → staging → prod). |
| Parent form | Main apply form. Holds a Sub Form widget and root-level `subFlowRules`. |
| Linkage | Parent references subforms via json-rules-engine rules, not a DB join. |
| Atomic deploy | Publishing a parent deploys all linked subforms in one transaction. Full rollback on failure. |

**Key constraints for story writing:**
- Only **one Sub Form widget** allowed per parent form
- Subform must be published at least once before parent can deploy
- Subforms are **off by default** per customer — enabled via `subFormsEnabledCustomers` config key
- Draft schemas are NEVER used during parent deploy — only published env columns
- Cross-env promotion: parent dev → qa cascades subform dev JSON to qa automatically

**Routes:**
- Dashboard subforms tab: `/:refnum/dashboard` (Subforms tab, enabled refnums only)
- Builder: `/:refnum/builder/subform-draft/:id/:selectedRefnum`
- Version history: `/:refnum/subform-version-history`

## Known gaps (open opportunities)

1. **Form Analytics is shallow.** Only completion-rate available; no
   field-level drop-off, no segment cohort analysis, no predictive signal.
2. **No A/B testing for forms.** Recruiters can't experiment with copy /
   field order / required vs optional.
3. **Field-level latency budget is not enforced.** Async typeahead and
   address validation can stall on slow connections.
4. **Conditional logic editor is text-rule based**, not visual; high error
   rate among Admin persona.
5. **Per-geo policy is implicit.** Admin must remember to toggle EEOC fields
   for US; no policy-by-geo template.
6. **Save & resume is single-device.** Mobile candidates lose progress when
   they switch devices.

## Adjacency

Form Builder ↔ **JAF** (consumer): every apply flow is a Form Builder form.
Form Builder ↔ **Phenom AI Core** (consumer): Fit Score reads form responses.
Form Builder ↔ **Conversational Assistant** (sibling): chatbot can fill forms.
Form Builder ↔ **Integrations Hub** (writer): writes to ATS on submit.
Form Builder ↔ **CMS** (read): copy and localization keys.
