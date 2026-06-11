# Past Epics & Delivered Initiatives

> Source: FY26 AOP Retrospective + FY27 AOP (Umesh Salunke)
> Last updated: 2026-06-11
> Use this file to avoid duplicate work and provide historical context to AI

---

## FY26 Delivered Initiatives

### EPIC-001: Phenom Apply (No ATS Integration) — ✅ DELIVERED

**Outcome:** End-to-end job application journey managed within Phenom, without ATS dependency.
**Delivered:**
- Job Specific Question (JSQ) support for CRM-created jobs
- Filter candidates based on JSQ questions
- Candidate Application View Experience
- EEO/Compliance handling
**Result:** 37 customers onboarded (vs target 20 — exceeded by 85%). Onboarding time: 6 hrs (target 5 hrs). Apply success: 99.94%.
**Jira:** PHEM project, Apply Platform POD

---

### EPIC-002: HRIT Self-Serve — Apply Config — ✅ DELIVERED

**Outcome:** Enable customers to configure and manage Apply without engineering dependency.
**Delivered:**
- Customer-facing Apply Config (APM via HRIT)
- Form-centric view for customers
- New Apply Config with GCC tool improvements
**Result:** 357 customers enabled (80%). SRs ↓ 2.29%. Adoption 100%.
**Key miss:** Dev Dependency still at 48% (target 25%) — customers enabled but still reliant for complex changes.

---

### EPIC-003: Simplified Form Builder Embedding — ⚠️ PARTIALLY DELIVERED (70%)

**Outcome:** Pre-built form library; embed Form Builder across Phenom products.
**Delivered:**
- Embed in CRM (JSQ, Events), Scheduling (Candidate Feedback), CMS
- Multi-page forms, mobile-responsive, embed forms
- Template library (25 → 96 forms published)
- 4 products embedded (vs target 5)
**Key miss:** HRIT customer-ready experience (25% delivered). Third-party integration via IX = 0%.

---

### EPIC-004: Incomplete Application Control — ⚠️ PARTIALLY DELIVERED (70%)

**Outcome:** Reduce incomplete applications; improve candidate experience.
**Delivered:**
- Form field level analytics (partial)
- Incomplete Apply Campaign via CRM
- Ability to restart incomplete applications
- Phenom Standard Apply (ATS Agnostic)
**Result:** Incomplete rate: 17.30% → 12.59% (target was <10%). CRM campaign: 200 customers enabled.

---

### EPIC-005: Apply Success % Improvement — ⚠️ PARTIALLY DELIVERED (70%)

**Outcome:** Improve apply success, reduce failures, build self-healing capability.
**Delivered:**
- ATS-specific and platform-specific failure identification and fixes
- Offline enablement for ATS: 6 → 6 (vs target 10-15)
- APM integration and traceability
- Proactive monitoring and alerting (100% alerts onboarded)
- Reactive incidents: 1 → 0
**Result:** Apply success: 99.65% → 99.82%. Tenants >5% failure: 10 → 3. Fix time: 2 days → 4 hrs (target 2 hrs).

---

### EPIC-006: Agent AI Features — ⚠️ PARTIALLY DELIVERED (50%)

**Outcome:** Agentic features for Apply (prefill, auto-fix, conversational config).
**Delivered:**
- Candidate Re-Engagement via email matching + CRM/TDP insights
- Automated Error Fixing (auto-detect & classify failures)
- Agentic Form Configuration (Planning, Reflection, Conversational agents) — partial
**Result:** Time to complete: 10 min → 7 min (target 5 min). Auto-fix: ~25% of failures. Onboarding: 24 hrs → 15 hrs.
**Key miss:** Agentic workflows not productionized. AI limited to "assistance" not "execution."

---

### EPIC-007: Workflow Orchestration Engine (Temporal / NIFI-Free) — ⚠️ PARTIALLY DELIVERED (70%)

**Outcome:** Standardize ATS integrations via Temporal-based orchestration.
**Delivered:**
- Workflow engine with core activities and prebaked subflows
- 5 ATS templates (vs target 5 — met)
- Connector Builder integration
**Result:** ATS via workflow engine: 2 → 5. New ATS onboarding time: 160 → 80 hrs target not yet achieved.

---

### EPIC-008: GCC Self-Serve Tools — ✅ DELIVERED

**Outcome:** Enable GCC to independently resolve customer cases.
**Delivered:**
- New Apply Config tool for GCC/OGD
- APM configuration via HRIT persona
- Customer-facing config improvements
**Result:** SLA compliance: 92% → 100%. GCC adoption: 70% (target 100%).

---

### EPIC-009: ATS Releases, Compliance & Customer Commits — ✅ DELIVERED

**Outcome:** Eliminate downsell/churn by filling ATS functionality gaps.
**Result:** Customer commits: 4 → 7/month. ATS compliance: 100%. SLA: 99%.

---

### EPIC-010: FedRamp Build Phase — ❌ NOT DELIVERED

**Outcome:** Enable federal government customers (Target: $8M opportunity).
**Reason for miss:** Deprioritized; resource allocation to other initiatives.
**FY27:** Re-committed. Includes: Tenant DB separation, no-PII logs, secure Mongo driver.

---

## Key Decisions (Do Not Repeat These Mistakes)

1. **Do NOT build AI as passive "co-pilot"** — FY26 miss. AI must be Agentic and execute, not just assist.
2. **Do NOT ship HRIT self-serve without guardrails** — Users fear breaking live flows. Always include "Safe Mode" and design-time validation.
3. **Do NOT underestimate Temporal migration risk** — Phase migration starting with new customers only.
4. **Do NOT scope Upsell without HRIT readiness** — Simplified Form Upsell = 0 in FY26 because HRIT couldn't self-serve. Product-led growth requires self-serve first.
5. **Dev Dependency is the #1 platform risk** — Every story that removes a config touchpoint is strategically important.

---

## FY26 AI Tools Used

| Tool | Usage | Impact |
|------|-------|--------|
| Cursor | Code generation, story drafting | Reduced story→code time from 8 hrs → 2 hrs |
| ChatGPT / Gemini | Engineering assistance | Individual velocity improvement |
| Bolt | Rapid prototyping | Faster MVP builds |
| Clueso | Documentation & video generation | Video creation 6 hrs → 1 hr |
| **Total savings** | | **~89 hours/month** across department |
