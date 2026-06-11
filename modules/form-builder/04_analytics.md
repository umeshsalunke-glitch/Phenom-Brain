# Forms / Apply — Metrics, OKRs & Analytics

> Source: FY27 AOP + Real Confluence Analytics Events
> Last updated: 2026-06-11

---

## Core Business KPIs (FY27 Targets)

| Metric | FY25 Actual | FY26 Actual | FY27 Target |
|--------|------------|------------|------------|
| Apply Success % | 99.65% | 99.82% | 99.90% |
| Apply Failure % | 0.35% | 0.18% | 0.10% |
| Incomplete Rate % | 17.30% | 12.59% | <5% |
| Tenants with >1% Failure | 77 | 38 | 0 |
| Tenants with >5% Failure | 10 | 3 | 0 |
| Avg Defects/month (customer) | 30 | 25 | 15 |
| SLA Compliance | 92% | 100% | 100% |
| Dev Dependency % | 45% | 48% | 20% |
| Apply Customers | 405 | 446 | 600 |
| Forms Published | 25 | 96 | 250 |
| Products Embedded | 2 | 4 | 8 |
| Phenom Apply (No ATS) customers | 0 | 37 | 50 |
| ATS via Workflow Engine | 2 | 5 | 10 |
| Onboarding Time (OnboardX) | 24 hrs | 20 hrs | <10 hrs |
| Support Tickets/month | 30 | 25 | 15 |
| Customer Commits/month | 4 | 5 | 5 |

---

## Financial KPIs

| Metric | FY26 Actual | FY27 Target |
|--------|------------|------------|
| ARR | $8.59M | $10.27M |
| New Business | $0.90M | $1.89M (+110%) |
| Upsell | $0.30M | $0.60M (+100%) |
| Renewal | $0.86M | $1.25M (+45%) |
| Churn | -$0.08M | -$0.05M |

---

## AI Efficiency KPIs (FY27 Targets)

| Metric | FY27 Target |
|--------|------------|
| AI workflow augmentation — User Stories | 10% |
| AI workflow augmentation — Design | 10% |
| AI workflow augmentation — Documentation | 10% |
| Hours saved — User Stories | 2 days/month |
| Hours saved — Design | 1 day/month |
| Hours saved — Documentation | 4 days/month |
| Hours saved — Frontend Dev | 18 hrs/month |
| Hours saved — Backend Dev | 22 hrs/month |
| Hours saved — QA Engineer | 28 hrs/month |
| Cursor adoption | 90% of engineers |
| Gemini adoption | 100% of engineers |

---

## Real Production Analytics Events

Source: [Confluence — Form Analytics Events Structure](https://phenompeople.atlassian.net/wiki/spaces/PIE/pages/57293111352)
Last synced: 2026-06-10

| Event Name | Triggered On | Key Data |
|-----------|-------------|----------|
| `form_page_open_event` | Page load (first render) | stepId, stepName, totalSteps, formId, formName |
| `form_step_open_event` | Next button clicked (steps 2+) | stepId, stepName, stepNumber, totalSteps |
| `form_step_submit` | Submit button clicked per step | stepId, stepNumber, isLastStep, formData (JSON) |
| `form_step_submit_error` | Step submit fails | stepId, stepNumber, formData |
| `form_final_submit` | Full form submitted successfully | isLastStep, formData (JSON) |
| `form_submit_error` | Final submit fails | stepId, stepNumber, formData |
| `form_field_change` | On field blur | stepId, field type, field key, field label, value |
| `form_file_upload` | File upload success | attachmentType, key, fileSize, fileType, fileName |
| `form_file_upload_error` | File upload fails | attachmentType, key, fileSize, fileType |
| `form_navigation_button_click` | Next/Previous clicked | stepId, isLastStep, buttonType |
| `form_crash_failure` | Form crash | stepId, refnum, productName, errorType, errorMessage |

All events carry: `sessionId`, `uniqueId`, `timestamp`, `clientToken`

---

## Analytics Gaps to Close in FY27 (Initiative 5)

These are the FY27 roadmap items for Form Analytics:

1. **Submission dashboards** — per-form submit rates, trends, drop-off visualization
2. **Field & page-level analytics** — which field caused abandonment
3. **Usage analytics** — Apply forms AND Simple Forms unified
4. **A/B testing capability** — test copy, field order, required vs optional
5. **Incomplete application control** — campaign triggers based on drop-off analytics

**Story implication:** When writing stories for Form Analytics, ensure ACs reference the real event names above (`form_final_submit`, `form_field_change`, etc.) and dashboards must tie to the OKR of reducing incomplete rate from 12.59% → <5%.

---

## Monitoring & Alerting (Apply Platform)

Source: [Confluence — Apply Critical Alerts](https://phenompeople.atlassian.net/wiki/spaces/PIE/pages/54715909536)

Key alerts that fire in production:
- **Average Failure Rate alert** — fires when apply failure % exceeds avg for tenant (P0)
- **Tenant >5% failure** — immediate escalation (currently 3 tenants, target 0)
- **HITL coverage** — 100% HITL SOP coverage target vs 15% in Q4'25

**SLA:** Time to identify & fix application failure = 2 hours (currently 4 hrs)
