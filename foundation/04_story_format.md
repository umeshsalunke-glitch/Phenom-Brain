# Phenom Story Format v2

Every story shipped from the story skill MUST conform to this template
exactly. The validators reject stories missing required fields.

---

## Hierarchy

```
Theme        →  Strategic intent (1+ year, e.g. "Win EMEA enterprise TA")
Initiative   →  Measurable outcome over 1–4 quarters (roadmap unit)
Epic         →  2–8 weeks of work delivering a feature/capability
Story        →  1–5 days, implementable slice, written as job story
Task         →  Hours, dev-internal coordination
```

Phenom canonical hierarchy. Use these names; do not introduce "Feature" as a
separate level — features are represented by Epics.

---

## Story template (Jira-ready)

```markdown
# <Story title — short, action-oriented>

## Identity
- ID:                  (auto)
- Theme:               <theme link>
- Initiative:          <initiative link>
- Epic:                <epic link>
- Module(s):           <Form Builder, JAF, …>
- Primary persona:     <Candidate | Recruiter | Sourcer | Hiring Manager |
                        TA Leader | Talent Marketer | Admin | HRIT |
                        Compliance/DPO>
- Secondary personas:  <list>
- Geo / Compliance:    <US | EU | UK | IN | APAC | LATAM | Global> +
                       <EEOC, OFCCP, GDPR, DPDP, CCPA, EU AI Act, NYC AEDT, …>
- Customer driver:     <customer name + commit link OR "Inbound roadmap">

## Job Story
When <trigger / situation>, I want to <action>, so that <outcome>.

## Narrative (2–3 paragraphs)
- Why this matters now
- How it fits into the module / initiative
- Key product context the engineer needs (no PRD-rewriting)

## Acceptance Criteria (Given / When / Then)
Minimum 5, including at least one unhappy path:
- Given …, When …, Then …
- Given …, When …, Then …
- Given …, When …, Then …  ← unhappy path

## Edge Cases
- Slow connection / mobile / partial data / expired session / multi-tab /
  geo edge / locale edge / tenant-policy edge / sensitive-data edge.

## Non-Functional Requirements (NFRs)
- Performance:      <budget — e.g. p95 < 1.5s, TTI < 3s on mobile>
- Security / PII:   <PII categories, encryption, access, retention>
- Accessibility:    WCAG 2.2 AA (mandatory) + concrete checks
- i18n / l10n:      <locales, RTL, copy keys>
- Observability:    <metrics, logs, traces, error budgets>
- Reliability:      <SLO, fallback, rate limits>

## Analytics
- Events:    <event_name_snake_case, …>
- Properties: <tenant_id, geo, locale, persona, …; PII hashed>
- Dashboards: <dashboard link or "new dashboard required">

## Integrations / Dependencies
- ATS / HRIS touchpoints: <Workday, SAP SF, Greenhouse, Oracle, …>
- Internal services:      <Phenom AI Core, Form Builder, CMS, …>
- Story dependencies:     <story IDs that must ship first>
- Feature flags:          <flag names>

## Definition of Ready
- [ ] AC reviewed by Eng lead
- [ ] Designs attached (Figma link)
- [ ] Tech approach approved (ADR linked)
- [ ] Compliance review complete (Compliance/DPO sign-off)
- [ ] Analytics events agreed with Analytics owner
- [ ] Risks identified

## Definition of Done
- [ ] All AC pass automated tests (unit + integration + E2E where needed)
- [ ] Analytics events fire in staging and verified in dashboard
- [ ] Accessibility audit pass (axe + manual screen-reader spot check)
- [ ] Localization verified for all in-scope locales
- [ ] Docs updated (internal + customer-facing where relevant)
- [ ] Compliance signed off (PII handling, audit log, retention)
- [ ] Observability live (metric, log, trace, alert)

## References
- PRD section:         <link>
- ADR:                 <link>
- Past similar stories:<links>
- Customer commit:     <link>
```

---

## Field rules (validator enforces)

| Field | Rule |
|---|---|
| Persona | Must come from `01_personas.md`. No generic "user". |
| Module | Must come from `00_taxonomy.md`. |
| Geo/Compliance | Required when story touches PII / decisioning / analytics. |
| Job Story | Must be in `When … I want to … so that …` form. |
| AC | ≥ 5 G/W/T items including ≥ 1 unhappy path. |
| NFR | All 6 NFR sub-fields present; no "TBD" unless explicitly justified. |
| Analytics | Events named `snake_case`, properties listed. |
| DoR/DoD | All checkboxes present even if empty (un-checked = open). |

Stories that fail any of these are rejected by the skill and re-drafted.
