# Form Builder — Analytics Surface (today + gap)

This file is critical because the demo Initiative is about **Form Analytics**.

## Real Analytics Events (Source: Confluence — Form Analytics Events Structure)

Source: [Confluence — Form Analytics Events Structure](https://phenompeople.atlassian.net/wiki/spaces/PIE/pages/57293111352)
Last synced: 2026-06-10

These are the **actual production events** fired by the Apply Form / Form Builder today:

| Event Name | Triggered On | Key Data |
|-----------|-------------|----------|
| `form_page_open_event` | Page load (first time) | stepId, stepName, totalSteps, formId, formName |
| `form_step_open_event` | Next button clicked (steps 2+) | stepId, stepName, stepNumber, totalSteps, formId |
| `form_step_submit` | Submit button clicked per step | stepId, stepNumber, isLastStep, formData (JSON) |
| `form_step_submit_error` | Step submit fails | stepId, stepNumber, formData |
| `form_final_submit` | Full form submitted successfully | stepId, isLastStep, formData (JSON) |
| `form_submit_error` | Final form submit fails | stepId, stepNumber, formData |
| `form_field_change` | On field blur | stepId, field type, field key, field label, value |
| `form_file_upload` | File upload success | attachmentType, key, label, fileSize, fileType, fileName |
| `form_file_upload_error` | File upload fails | attachmentType, key, label, fileSize, fileType, fileName |
| `form_navigation_button_click` | Next/Previous clicked | stepId, isLastStep, buttonType (Next/Previous) |
| `form_crash_failure` | Form crash | stepId, refnum, productName, errorType, errorMessage |

All events carry: `sessionId`, `uniqueId`, `timestamp`, `clientToken`

## What we measure today

- Form page opens (`form_page_open_event`)
- Form submits (`form_final_submit`)
- Submit errors (`form_submit_error`, `form_step_submit_error`)
- Step-level navigation (`form_step_open_event`, `form_navigation_button_click`)
- Field changes on blur (`form_field_change`)
- File uploads success/failure
- Form crash failures

Dashboard: `phenom-analytics:forms-overview` (tenant-scoped).

## Known gaps (these drive the Initiative)

1. **Field-level drop-off.** We don't know which field made the candidate
   leave. Need per-field interaction + abandonment events.
2. **Segment cohorts.** No breakdown by geo, locale, device, source, campaign,
   referrer, job category.
3. **Step-level funnel.** Multi-step forms have no per-step view.
4. **Time-on-field.** No signal on which fields take too long.
5. **Error patterns.** We don't aggregate the most common validation errors
   per field.
6. **Re-entry rate.** No measure of how often candidates re-enter the form
   from save-and-resume.
7. **Predictive signal.** No "this field is hurting your funnel — consider
   making it optional".
8. **Recruiter A/B testing.** No experiment harness for forms.

## Proposed event taxonomy (to fill the gap)

Naming convention: `form_<entity>_<action>` in `snake_case`. All events carry
`tenant_id`, `form_id`, `form_version`, `geo`, `locale`, `device_class`,
`referrer`, `campaign_id?`, `session_id` (rotating), `persona`.

Candidate-facing PII is **never** in event payloads; only hashed IDs.

| Event | When it fires | Key properties |
|---|---|---|
| `form_opened` | First render of step 1 | source, referrer |
| `form_step_viewed` | Each step render | step_index, step_name |
| `form_field_focused` | Field gains focus | field_id, field_type, time_since_step_open_ms |
| `form_field_blurred` | Field loses focus | field_id, was_valid, attempts |
| `form_field_validation_error` | Inline error shown | field_id, error_code |
| `form_field_value_changed` | Value changed (debounced) | field_id, value_present, was_required |
| `form_step_completed` | Step passes validation, advances | step_index, time_on_step_ms |
| `form_step_abandoned` | Candidate leaves step (route, tab close, idle > N min) | step_index, last_field_focused, time_on_step_ms, abandon_reason |
| `form_draft_saved` | Auto-save fires | step_index, fields_filled |
| `form_resumed` | Candidate returns to draft | gap_ms, device_change |
| `form_submitted` | Submit successful | duration_ms, retries, success |
| `form_submit_failed` | Submit error | error_code |

## Proposed analytics dashboards

1. **Per-form funnel** — by step, with field-level drop overlay.
2. **Per-form segment view** — by geo / locale / device / source / campaign.
3. **Field health view** — error rate, time-on-field, abandonment-after-focus.
4. **Per-tenant TA leader dashboard** — week-over-week form performance with
   alerts on regression.

## Predictive recommendation engine (next-step feature)

Phenom AI Core consumes event stream → emits structured recommendations:

- "Making *Field X* optional may recover ~12% of EMEA mobile drops"
- "Step 3 is 40% above platform p95; consider splitting"
- "GDPR consent step has 18% drop in DE locale — add purpose statement variant"

Recommendations are **suggestions** for Admin/Recruiter — never auto-applied
without human review (preserves human-in-the-loop for AEDT/AI Act compliance).
