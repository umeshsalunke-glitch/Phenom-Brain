# Forms / Apply — Real Personas

> Source: FY27 AOP + Product Knowledge
> Last updated: 2026-06-11

---

## External Personas (Customer-Facing)

### 1. Candidate
**Who:** Job seekers applying to roles via Phenom-powered career sites.
**Segments:**
- Standard candidates (desktop, structured apply)
- Mobile / HVH candidates (hourly/frontline, high-volume hiring — need Voice-to-Fill)
- Returning candidates (partially completed applications — need Smart Resume)
- International candidates (30+ locales, RTL languages)

**Jobs they need done:**
- Complete a job application quickly (<5 min target for FY27)
- Resume a previously started application without starting over
- Pre-fill their info from existing profile (TDP signals)
- Apply via mobile without typing long-form answers (Voice-to-Fill)
- Understand what data is being collected (GDPR/DPDP consent)

**Pain points today:**
- Incomplete rate: 12.59% (target <5%)
- Average time to apply: 8 min (target 4 min)
- No voice option on mobile for long answers
- Losing progress when switching devices

---

### 2. Recruiter
**Who:** Internal TA team members who configure pre-screen forms and review applications.
**Jobs they need done:**
- Build and configure pre-screen / qualification forms (knockout questions)
- View candidate application data before submission (RIA)
- Configure conditional logic without Admin dependency
- See which candidates failed and why

**Pain points today:**
- Conditional logic editor is text-rule based — too complex
- RIA (Recruiter Interface for Applications) has 0.25% failure rate
- Cannot see field-level analytics on form performance

---

### 3. HRIT (HR Information Technology / HR Admin)
**Who:** Customer-side technical admin who configures and manages forms, apply flows, and tenant settings.
**This is the PRIMARY UPSELL PERSONA for FY27.**

**Jobs they need done:**
- Build and publish new apply forms in <1 hour (target)
- Modify existing configurations WITHOUT engineering help
- Set up role-based access control for form builders
- Manage multi-language forms
- Style forms to inherit parent site branding
- Apply-level: modify field rules, promotion logic, ATS field mappings

**Pain points today:**
- Dev Dependency at 48% — HRIT still relies on Phenom Engineering for most changes
- Fear of breaking live forms (needs "Safe Mode" guardrails)
- No styling inheritance — every form needs manual branding
- Upsell: 0 Simplified Form upsells in FY26 because HRIT can't self-serve

**FY27 target:** 100% HRIT customer adoption on self-service tools, dev dependency → 20%

---

### 4. GCC (Global Customer Care)
**Who:** Phenom's internal customer support/service team that handles customer tickets and config changes.
**Jobs they need done:**
- Resolve customer config issues WITHOUT raising a dev ticket
- Debug apply failures and root-cause in <2 hours (target)
- Make configuration edits (field rules, logic, ATS mappings) independently
- Onboard new customers using OnboardX
- Promote forms across environments (dev → qa → staging → prod)

**Pain points today:**
- Dev dependency for GCC: 40% (target 20%)
- Average resolution time (ADR): 7 days (target <5 days)
- SLA compliance: 100% (maintained, must sustain)
- Monthly support tickets: 25 (target 15)

---

### 5. OGD (On-Ground Delivery / Implementation)
**Who:** Phenom's field delivery team that onboards new customers and configures forms for go-live.
**Jobs they need done:**
- Onboard new customers for Apply in <10 hours (FY27 target; currently 20 hrs)
- Configure ATS integrations using OnboardX templates
- Validate configurations catch errors at design-time, not after go-live
- Resolve UAT-phase bugs before customer escalations

**Pain points today:**
- Onboarding time: 20 hrs (target <10 hrs)
- Customer UAT defects: 25/month (target 15)
- High manual effort for discovery → config pipeline

---

## Internal Personas

### 6. Engineering (Phenom Dev Team)
**Jobs they need done:**
- Get clear, complete, testable stories to build from
- Understand ATS integration constraints (Workday, SAP, Greenhouse, etc.)
- Work within Temporal workflow orchestration
- Leverage AI for code generation, testing, documentation

**FY27 AI context:**
- Cursor adoption: 90% of engineers
- Gemini: 100%
- Expected: 22 hrs/month saved per Backend Dev, 18 hrs/month per Frontend Dev

---

### 7. Product Manager (Umesh Salunke — YOU)
**Jobs you need done (this Brain serves YOU):**
- Write effective Epics and Stories from roadmap/requirement inputs
- Validate stories are INVEST-compliant before handing to dev
- Push stories to PHEM Jira automatically
- Track initiative progress against FY27 OKRs
- Prepare VP-level communication and weekly updates

---

## Persona × Feature Matrix (for story routing)

| Initiative | Primary Persona | Secondary |
|-----------|----------------|-----------|
| Smart Resume / Dynamic Form | Candidate | TDP Team |
| Voice-to-Fill | Candidate (HVH/Mobile) | Accessibility |
| Apply Success % | GCC, OGD | Engineering |
| HRIT Self-Serve / Safe Mode | HRIT | GCC |
| Form Analytics | Recruiter, HRIT | Engineering |
| Universal Form Engine | Engineering | OGD |
| Form Embed SDK | HRIT, CRM PM | Engineering |
| Temporal Migration | Engineering | OGD |
| OnboardX / 24X | OGD | GCC |
| FedRamp | Engineering | Compliance/DPO |
