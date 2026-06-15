# Form Builder — Exemplar Stories (gold standard)

Five hand-picked, gold-standard past stories used as in-context examples for
the story skill. The skill retrieves the closest 1–2 of these (semantic
similarity) to seed style + structure for new generations.

NOTE: Replace these stub examples with **3 real gold-standard stories** that
PMs at Phenom consider exemplary. The skill uses these for style-matching
without copying content.

---

## Exemplar 1 — Field-level interaction events

# Capture per-field interaction & abandonment events on JAF

## Identity
- Theme: Win EMEA enterprise TA
- Initiative: Reduce JAF drop-off in EMEA/APAC by 15%
- Epic: Field-level form analytics
- Module(s): Form Builder, Phenom AI Core (downstream consumer)
- Primary persona: TA Leader
- Secondary personas: Recruiter, Compliance/DPO, Phenom Engineering
- Geo / Compliance: Global; GDPR, DPDP (consent for analytics)
- Customer driver: Inbound roadmap

## Job Story
When **I'm a TA Leader looking at why my JAF drop is high in EMEA mobile**,
I want to **see which specific field is making candidates leave**, so that
**I can fix the field instead of guessing**.

## Narrative
Today our Form Analytics shows aggregate completion but tells us nothing about
which field caused a candidate to leave. We will instrument every field with
focus / blur / valid / invalid / abandoned events, with rich properties
(tenant, geo, locale, device class, step). Events are non-PII (hashed IDs
only) and flow through the existing analytics pipeline. Consent for analytics
is captured via the existing GDPR/DPDP banner; storage geo follows tenant
policy.

## Acceptance Criteria (Given / When / Then)
- Given a candidate opens a JAF on a 3G mobile, When they focus on a field
  and leave the step without completing it, Then a `form_step_abandoned` event
  fires with `last_field_focused`, `time_on_step_ms`, `step_index`.
- Given a candidate triggers an inline validation error, When the error is
  shown, Then a `form_field_validation_error` event fires with `field_id`,
  `error_code` (not the value).
- Given an EU tenant has not consented to analytics, When events would fire,
  Then no event leaves the device; a counter `analytics_suppressed_by_consent`
  is recorded server-side from a separate consent-state channel.
- Given the analytics pipeline is degraded, When events queue locally, Then
  they are flushed within 24h with same-day TTL and never duplicated
  (idempotency key per session_id+event_seq).
- Given an Admin renames a field, When the field's `field_id` is stable, Then
  events continue to fire under the stable id and the rename is logged.
- (Unhappy path) Given a candidate uses an ad-blocker that suppresses our
  analytics SDK, When the candidate completes the form, Then `form_submitted`
  still fires server-side via fallback, and a `client_analytics_blocked` flag
  is set.

## Edge Cases
- Slow connection / batch buffering.
- Multi-tab on same form (de-dupe by tab id).
- Save & resume across devices (events merge under same `candidate_id` hash).
- Localized validation messages (event records `error_code`, not the text).

## Non-Functional Requirements
- Performance: client event emit p95 ≤ 50ms (non-blocking).
- Security / PII: no PII values in payloads; only hashed IDs. Sensitive PII
  fields excluded from event firing entirely.
- Accessibility: events do not change focus or announce.
- i18n / l10n: events locale-tagged.
- Observability: emit-rate metric, drop-rate metric, validation-error
  histogram, alert on >5% drop-rate vs 7d baseline.
- Reliability: idempotent; at-least-once; 24h client buffer.

## Analytics
- Events: form_field_focused, form_field_blurred, form_field_validation_error,
  form_step_abandoned, form_step_completed.
- Properties: tenant_id, form_id, form_version, step_index, field_id,
  field_type, device_class, geo, locale, persona, session_id.
- Dashboards: new `field-health` dashboard (per tenant).

## Integrations / Dependencies
- Phenom Analytics Pipeline (write).
- Consent Service (read; suppress events if consent absent).
- ATS integrations: unaffected.
- Dependencies: none.
- Feature flags: `ff_field_level_analytics_v1`.

## Definition of Ready
- [x] AC reviewed by Eng lead
- [x] Designs not required (no UI)
- [x] Tech approach approved (ADR-FB-014)
- [x] Compliance review complete
- [x] Analytics events agreed with Analytics owner
- [x] Risks identified

## Definition of Done
- [ ] Unit + integration tests for each event
- [ ] Events validated in staging dashboard
- [ ] Consent suppression verified in EU staging
- [ ] Observability live (dashboard + alert)
- [ ] Docs published in internal wiki

## References
- PRD: /confluence/form-analytics-v2
- ADR: /adr/FB-014
- Past similar stories: STORY-12331 (consent-gated analytics on Career Site)
- Customer commit: n/a

---

(Add Exemplars 2–5 here. Suggested topics: 2) Per-step funnel dashboard,
3) Save & resume cross-device, 4) Per-geo policy template, 5) Recruiter
in-product A/B test of form copy.)
