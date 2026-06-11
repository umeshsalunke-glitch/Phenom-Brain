# Module Brain — Forms / Apply Platform

> Source: FY27 AOP + Q2 Individual Roadmap (Umesh Salunke)
> Last updated: 2026-06-11

---

## What is this product?

**Forms/Apply** is the core data-collection and job-application infrastructure for Phenom's ITX platform. It is divided into **3 product areas (PODs)**:

| POD | Responsibility | Engineers |
|-----|---------------|-----------|
| Apply Platform | Runtime reliability, apply success, workflow orchestration, ATS integrations, platform stability | 10 |
| Config / Self Serve | UX/UI, HRIT self-serve, GCC tooling, onboarding efficiency, analytics | 5 |
| Simplified Form (Phenom Forms) | Form Builder, embed across TXM products, multi-use-case forms | 4 |

**Leadership:**
- PM: Umesh Salunke
- APM: Tejesh Reddy
- Engineering Manager: Ravi Mandala
- Director of Product: Prakash Sajjala
- Director of Engineering: Pramod Dharbhashayanam
- Director of UX: Nitin Kulkarni
- Total Engineers: 19

---

## Scope — What surfaces does this product power?

| Surface | Module | Form Types |
|---------|--------|-----------|
| JAF (Apply flow) | Candidate Experience | Application form, screening questions, EEOC/OFCCP/diversity, work-eligibility, references |
| Phenom Apply (No ATS) | Candidate Experience | End-to-end native apply without ATS |
| Pre-screen | Recruiter Experience | Knockout, qualification, role-specific |
| Internal mobility | Employee Experience | Internal apply, gig interest, mentor request |
| Simple Forms | Multi-product | Events, feedback, surveys, onboarding, scheduling |
| CRM Forms | CRM | Job-specific questions (JSQ), candidate feedback |
| HVH (High Volume Hiring) | Candidate Experience | Lead forms, rapid apply, voice-to-fill |
| Tenant admin config | HR / HRIT Experience | Tenant-level field libraries, validation rules |

---

## Current Capabilities (FY26 shipped)

- Drag-and-drop builder (Admin persona)
- 30+ field types (text, number, date, dropdown, MCQ, file upload, esign, consent toggle, address-with-typeahead, locale-aware phone, etc.)
- Conditional logic (show/hide, require/optional, branch)
- Multi-step forms with progress bar; mobile-first responsive
- Per-tenant brand theming (colors, logo, typography)
- Compliance-aware fields (EEOC/OFCCP/diversity; GDPR/DPDP consent; PII flagging)
- Localization: copy via Phenom CMS; 30+ locales; RTL support
- ATS integrations: Workday Recruiting, SAP SF Recruiting, Greenhouse, Oracle Recruiting Cloud, iCIMS — on submit
- Audit log per form submission
- **Subforms** (shipped Q2 2026): reusable, independently-versioned form sections conditionally loaded in parent form
- **Simple Form Builder**: embed forms across CMS, CRM, Scheduling, HRM products
- **Apply Config (HRIT self-serve)**: customer-facing config tool — 357 customers enabled (80%)
- **Phenom Apply (No ATS)**: 37 customers (exceeded target of 20)
- **OnboardX / 24X**: accelerated ATS onboarding (from 24 hrs → ~20 hrs)
- **Workflow Orchestration Engine**: Temporal-based (NIFI-free migration in progress); 5 ATS onboarded

---

## FY27 Strategic Themes (3 Operating Themes)

### Theme 1: Agentic Configuration (Manual → AI-Driven)
- Deploy AI Agents that plan, build, and validate forms from natural language prompts
- OnboardX: auto-populate form rules from discovery data (reduce setup by 45%)
- HRIT Self-Serve "Safe Mode": guardrailed builder for customers, zero engineering dependency
- Design-time validation agents preventing invalid configs from reaching production
- **Target:** Dev Dependency ↓ from 48% → 20%

### Theme 2: Runtime Resilience & Candidate Experience via AI
- Voice-to-Fill: press-and-hold mic → speech-to-text, mobile-first, accessibility-compliant
- Self-Healing Infrastructure: Auto-Fix Agents detect and remediate integration errors in real-time
- Smart Resume: returning candidates deep-linked to exact drop-off point using TDP signals
- Dynamic Validation: Headless Rule Engine for consistency across HVH and Standard flows
- **Target:** Apply Success 99.82% → 99.90%; Incomplete Rate 12.59% → <5%

### Theme 3: Unified, Governed, Scalable Form Architecture
- Universal Form Engine: merge Apply + Simple Form backends into one platform
- Form Embed SDK: deploy forms inside CRM, CMS, Scheduling, Gigs with style inheritance
- Temporal Migration: re-platform orchestration to Temporal (reduce new ATS onboarding 160 hrs → 80 hrs)
- Governance & Versioning: change management logs tracking who changed what config
- **Target:** Forms published ↑ 96 → 250; Products embedded ↑ 4 → 8

---

## Revenue Context (for story prioritization)

| Metric | FY25 Actual | FY26 Actual | FY27 Target |
|--------|------------|------------|------------|
| ARR | $6.22M | $8.59M | $10.27M |
| YoY Growth | — | 38% | 20% |
| New Business | $0.30M | $0.90M | $1.89M |
| Upsell | $0.24M | $0.30M | $0.60M |
| Apply Customers | 405 | 446 | 600 |

**Key strategic shift FY27:** Growth engine switches from retention-led → product-led + new business.

---

## Known Gaps (Open Opportunities for Stories)

1. **Dev Dependency at 48%** — customers still rely on engineering for config changes. Target: 20%.
2. **Simplified Form upsell = 0** (target was 10 in FY26). Value prop not compelling standalone.
3. **Incomplete rate at 12.59%** — target <5%. Main lever: Smart Resume + field-level analytics.
4. **Agentic config not productionized** — AI limited to "assistance" not "execution" in FY26.
5. **Temporal migration incomplete** — legacy NIFI orchestration still used for most ATS flows.
6. **Form Analytics shallow** — field-level drop-off not tracked. A/B testing not available.
7. **FedRamp not delivered** — target $8M revenue opportunity; 0 delivered in FY26.
8. **Voice-to-Fill not shipped** — critical for HVH/mobile-first hiring market.

---

## Adjacency / Dependencies

- Forms/Apply ↔ **TDP (Talent Data Platform)**: Smart Resume, candidate matching, prefill signals
- Forms/Apply ↔ **CRM**: JSQ creation, incomplete application campaigns, candidate re-engagement
- Forms/Apply ↔ **Automation / HVH Team**: Unified Apply schema and API
- Forms/Apply ↔ **IX (Integration Experience)**: ATS connectors, Temporal workflow, field mapper
- Forms/Apply ↔ **CMS**: localization keys, form embedding, style inheritance
- Forms/Apply ↔ **QA Hub**: defect coverage, shift-left testing
- Forms/Apply ↔ **APM**: observability, alerting, incident response
- Forms/Apply ↔ **HRIT customers**: self-serve config, form building
- Forms/Apply ↔ **GCC/OGD**: support resolution, customer unblocking
