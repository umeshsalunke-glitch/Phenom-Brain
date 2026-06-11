# FY27 Roadmap — Forms / Apply Platform

> Source: FY27 Annual Operating Plan (Umesh Salunke)
> Last updated: 2026-06-11
> PM: Umesh Salunke | Director: Prakash Sajjala

---

## Q2 FY27 Committed Initiatives (Individual Roadmap)

### Apply Platform POD

| # | Initiative | Why | Key Features | Success Metrics |
|---|-----------|-----|-------------|----------------|
| 1 | **Dynamic Form for Incomplete & Returning Candidates** | Reduce abandonment; drive re-engagement via intelligent prefill | AI-based candidate matching (email + CRM/TDP signals), auto-resume from last incomplete step, auto-populate known fields | Time to apply ↓ 50% (8→4 min), Incomplete apps ↓ <10% |
| 2 | **Voice to Fill Experience** | Mobile-first, accessible apply; reduce effort for long-form responses | Press-and-hold mic → speech-to-text, voice/text/visual switch, mobile & accessibility optimized | ↑ Completion for long forms, ↓ effort per application, ↑ Mobile Apply adoption |
| 3 | **Apply Success % Improvement** | Fix ATS/Platform failures; reduce TAT to resolve failures | ATS-specific, platform-specific, customer-specific failure fixes; auto/self-healing; HITL SOP improvement | Apply Success 99.90%, Tenants >5% failure = 0, Tenants >1% failure = 20, Fix time = 2hrs, ATS offline = 15, HITL = 100% |
| 4 | **Product Quality — Shift Left (Tech Debt)** | Reduce UAT defect leakage | 100% apply onboarding coverage, Gen AI for misconfiguration, validation framework, observability gaps | UAT defects ↓ 50%, post-go-live defects ↓ 33% |
| 5 | **FedRamp Build Phase (Tech Debt)** | Enable federal government customers (~$8M opportunity) | Tenant DB separation, no-PII logs, secure Mongo driver, self-hosted replacement | Federal customers enabled, revenue unlocked |
| 6 | **Customer Commits** | Unblock OGD + new customers; platform reusability | Bouygues (IM Profile resume prefilling), Wellster, Illinois Worker, Eco Lab | 6 customer commits delivered |
| 7 | **BAU** | Support OGD/GCC, SLA compliance | GPS unblocking, GCC unblocking, triage | OGD unblocked = 7/month, GCC unblocked = 10/month, SLA = 99% |

### Config / Self Serve POD

| # | Initiative | Why | Key Features | Success Metrics |
|---|-----------|-----|-------------|----------------|
| 8 | **Self Serve Tools for GCC** | Enable GCC to resolve cases independently | Resume Edit Support, Field Rule Logic, New Apply Config Addon Features | GCC Dev Dep ↓ 30%, SLA 99%, ADR 5 days, 100% GCC adoption |
| 9 | **AI-Driven Debugging** | Turn debugging into guided AI workflow | AI explains rule behavior + failures, suggested fixes with confidence scoring, guided resolution | ↓ UAT bugs, ↓ Support bugs, ↓ Onboarding time |
| 10 | **Customer Onboarding Efficiency (24X)** | Reduce onboarding time; improve OGD experience | ATS support for 24X — Workday (80%→95%), SAP SF | Customers via OnboardX = 6, OGD form creation < 8 hrs |

### Phenom Forms POD

| # | Initiative | Why | Key Features | Success Metrics |
|---|-----------|-----|-------------|----------------|
| 11 | **Customer-Ready Form Builder (HRIT)** | Make Form Builder fully self-service for customers | Styling inheritance from parent domain, multi-language support, role-based access control | Customers enabled = 10+, Time to build <1 hr, Adoption 100% |
| 12 | **Form Analytics** | Make forms measurable and optimizable | Submission dashboards, field & page-level analytics, A/B testing, usage analytics (Apply + Simple Form) | ↓ Incomplete apps, ↑ conversion, data-driven UX decisions |

---

## FY27 Full Annual Initiatives (9 Strategic Initiatives)

### Initiative 1: Agentic AI-Driven Features

| # | Feature | Impact |
|---|---------|--------|
| 1 | Dynamic Form for Incomplete & Returning Candidates | Time to apply ↓ 50%, Incomplete ↓ <10% |
| 2 | Voice-to-Fill Experience | ↑ Mobile completion, ↑ accessibility |
| 3 | Agentic Form Configuration & Auto-Healing | 100% auto-fix known failures, onboarding ↓ 50%, near-zero config failures |

### Initiative 2: Unified Apply/Form Experience

| # | Feature | Impact |
|---|---------|--------|
| 1 | Unified Form Schema API (HVH + Standard Apply) | 25 customers on unified apply, 5 ATS supported, avg time <5 min |

### Initiative 3: Customer-Facing Self Serve (Form Management + Simple Form UX)

| # | Feature | Impact |
|---|---------|--------|
| 1 | Persona-based Apply Form Builder UX, form-centric config, guardrails | 100% customers enabled, SRs ↓ 50%, HRIT adoption 100% |
| 2 | GCC self-serve: config edits, language translation, form promotion, unified UX | GCC dev dep ↓ 20%, SLA 99%, ADR ↓ 5 days |
| 3 | AI-driven debugging: rule explainability, root cause, guided resolution | ↓ UAT bugs, ↓ support bugs |

### Initiative 4: Phenom Form Builder Platform

| # | Feature | Impact |
|---|---------|--------|
| 1 | Simple Form + Apply Form — Universal Form Engine merge | Reduced maintenance, faster ATS onboarding, no duplicate investment |
| 2 | Embed Form Builder across TXM: CRM, ERM, CMS, Scheduling, HVH | 5 products embedded, 50+ forms published |
| 3 | Customer-Ready Form Builder: styling inheritance, multi-language, RBAC | 50+ customers, time to build <1 hr |
| 4 | Third-party app connections via Integration Platform | 5+ integrations, <10 hrs per form submission integration |

### Initiative 5: Form Analytics

| # | Feature | Impact |
|---|---------|--------|
| 1 | Submission dashboards, field/page analytics, A/B testing, usage analytics | Incomplete ↓ <10%, ↑ conversion, data-driven UX |

### Initiative 6: Apply Platform Stability & Quality

| # | Feature | Impact |
|---|---------|--------|
| 1 | Apply Success % Improvement + HITL | Apply Success 99.90%, 0 tenants >5% failure |
| 2 | RIA Revamp (Dynamic Form Support) | RIA Failure Rate 0% (vs 0.25% Q4'25) |
| 3 | Quality + shift-left + Gen AI for misconfiguration | UAT defects ↓ 50%, post-go-live ↓ 33% |
| 4 | Robust alerting for missed data + APM | Incidents = 0, triage time ↓ 60% |

### Initiative 7: ATS Releases, Security, Compliance & Customer Commits

Adherence to ATS changes, Govt compliance, customer commits. Platform compatibility 100%.

### Initiative 8: Tech Debt — Apply Orchestration Workflow (NIFI-Free / Temporal)

| Metric | Current | Target |
|--------|---------|--------|
| Reusable workflow templates | 2 | 10+ |
| Pre-built workflow templates | 4 | 10+ |
| Time to onboard new ATS | 160 hrs | 80 hrs |
| ATS via workflow engine | 5 | 8 |

### Initiative 9: BAU / KTLO

- OGD unblocking: 7 customers/month
- GCC unblocking: 10 customers/month
- SLA compliance: 99%

---

## FY26 Retrospective — Initiative Delivery Status

| Initiative | Status | Key Note |
|-----------|--------|---------|
| Phenom Apply (No ATS) | ✅ Delivered (100%) | 37 customers vs target 20 |
| Agent AI Features | ⚠️ Partially Delivered (50%) | AI limited to assistance, not execution |
| HRIT Self-Serve (Apply Config) | ✅ Delivered (100%) | 357 customers enabled |
| Simplified Form Builder | ⚠️ Partially Delivered (70%) | Embedded in 4 products; HRIT-ready = 25% |
| Incomplete Application Control | ⚠️ Partially Delivered (70%) | Rate improved from 17.3% → 12.59% |
| Apply Success Improvement | ⚠️ Partially Delivered (70%) | Success improved, but fix time still 4 hrs |
| ATS Releases / Customer Commits | ✅ Delivered (100%) | 7 commits/month |
| Workflow Orchestration Engine | ⚠️ Partially Delivered (70%) | 5 ATS onboarded |
| BAU / KTLO | ✅ Delivered (100%) | 100% SLA compliance |
| FedRamp | ❌ Not Delivered | 0 revenue vs $0.25M target |
| Simplified Form Upsell | ❌ Not Delivered | 0 upsells vs target 10 |
| Dev Dependency Reduction | ❌ Not Delivered | 48% actual vs 25% target |
