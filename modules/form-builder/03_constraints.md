# Forms / Apply — Technical Constraints & Boundaries

> Source: FY27 AOP + Real Confluence Data
> Last updated: 2026-06-11

---

## Performance Constraints

| Constraint | Current State | FY27 Target |
|-----------|--------------|------------|
| Apply Success % | 99.82% | 99.90% |
| Apply Failure % | 0.18% | 0.10% |
| Time to fix application failure | 4 hours | 2 hours |
| Tenants with >1% failure rate | 38 | 0 |
| Tenants with >5% failure rate | 3 | 0 |
| Average time to apply | 8 minutes | 4 minutes |
| Incomplete application rate | 12.59% | <5% |
| HITL coverage | 15% (Q4'25) | 100% |
| ATS offline enablement | 6 ATS | 15 ATS |

---

## Architecture Constraints

### Apply Orchestration (Critical Tech Debt)
- **Current:** Legacy NIFI-based orchestration for most ATS integrations
- **Target:** Temporal-based orchestration engine (NIFI-Free)
- **Impact of legacy:** New ATS onboarding takes 160 hours (target 80 hrs after Temporal)
- **Migration rule:** Phase migration — new customers on Temporal first; existing customers migrated gradually
- **Risk:** Migrating Temporal too fast slows feature release. Mitigation: phased rollout.

### Form Schema
- All form definitions stored as JSON (`schema`, `uiSchema`, `subFlowRules` at root)
- Subforms stored in separate tables (`subformDrafts`, `subforms`, `subformVersions`)
- Atomic deploy: parent + all linked subforms publish in one transaction (full rollback on failure)
- Draft schemas NEVER used during parent deploy — only published env columns
- Feature flagged: `subFormsEnabledCustomers` config key (off by default)

### ATS Integration Boundaries
**Supported ATS integrations (on-submit data write):**
- Workday Recruiting
- SAP SuccessFactors Recruiting
- Greenhouse
- Oracle Recruiting Cloud
- iCIMS
- 5 ATS onboarded via Temporal workflow engine (as of FY26)

**Hidden field constraint:** PII/form field values hidden by conditional logic must be SUPPRESSED at the ATS write boundary — not just at UI level. All 5 major connectors must enforce this.

### Compliance Hard Rules
- **EEOC/OFCCP fields:** Cannot be conditionally hidden without Compliance/DPO review. Always display under separate consent banner.
- **GDPR/DPDP:** Consent capture mandatory for EU/India candidates. Consent fields cannot be made optional.
- **PII:** Candidate field values used in conditional logic evaluated CLIENT-SIDE only. No condition values transmitted to server pre-submission. Hidden field values stripped at submit boundary and NOT logged.
- **FedRamp (in-progress):** Tenant DB separation, no request/response PII in logs, secure Mongo driver, self-hosted CDN.

---

## Scalability Constraints

| Constraint | Limit |
|-----------|-------|
| Conditional rules per form | Up to 20 (current design) |
| Rule evaluation budget (client-side) | p95 ≤ 50 ms |
| Form TTI (mobile 4G, ≤20 rules) | ≤ 2 seconds |
| Subforms per parent form | 1 Sub Form widget |
| Locales supported | 30+ (including RTL: AR, HE) |
| Form environments | dev → qa → staging → preview → prod |

---

## Organizational Constraints (For Story Scoping)

| Constraint | Impact on Story Writing |
|-----------|------------------------|
| Dev Dependency at 48% (target 20%) | Stories for HRIT must not require engineering for config changes |
| GCC dependency at 40% (target 20%) | Stories for GCC tools must be fully self-serve |
| 19 engineers across 3 PODs | Stories must be clearly POD-attributed |
| Apply Platform = 10 engineers | Highest capacity; prioritize reliability + stability |
| Config/Self Serve = 5 engineers | Focus: UX, HRIT, GCC, onboarding |
| Simplified Form = 4 engineers | Focus: Form Builder features, embed, analytics |

---

## Key Technical Decisions (Architecture Decision Records)

| ID | Decision | Rationale |
|----|---------|-----------|
| DECISION-001 | Event-driven, client-side conditional logic engine | Field show/hide must execute without page reload; p95 ≤ 50ms budget |
| DECISION-002 | Temporal workflow engine for orchestration (NIFI-Free) | Reduce new ATS onboarding from 160 → 80 hrs; easier debugging |
| DECISION-003 | Atomic deploy: parent + all subforms in one transaction | Prevents version mismatch between parent form and subforms across environments |
| DECISION-004 | Universal Form Engine: merge Apply + Simple Form backends | Reduce duplicate maintenance; enable feature parity across Apply and non-Apply forms |
| DECISION-005 | Feature-flag all new features (`ff_*`) with canary at 5% | Reduce rollout risk; allow staged enablement per customer |

---

## What Is OUT OF SCOPE for Story Writing

- **Do NOT design stories** that require engineering for standard HRIT config changes (violates FY27 target)
- **Do NOT auto-push to Jira** without PM confirmation (guardrail)
- **Do NOT store PII** in analytics events or log files
- **Do NOT scope conditional logic** on EEOC/OFCCP/GDPR fields without noting compliance review dependency
- **Do NOT** create stories that merge Temporal migration with new feature work in same sprint (migration risk)
