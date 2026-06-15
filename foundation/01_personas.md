# Phenom Personas

These are the canonical personas used in every Phenom story. Always use the
exact persona name (capitalized) in job stories. Never use generic "user".

## Candidate-side personas

### Candidate (external)
- **Goal:** Find, apply to, and stay informed about relevant roles with minimum
  friction.
- **Devices:** 70% mobile, 30% desktop. Often slow connections (esp. APAC/EMEA).
- **Pain:** Long forms, re-entering data, opaque status, unclear job fit.
- **Sensitivity:** PII, consent, candidate fairness, EEOC/OFCCP/GDPR/DPDP.

### Internal Candidate (employee applying internally)
- **Goal:** Discover internal roles, gigs, mentors without HR-side friction.
- **Pain:** Worried about visibility to current manager; wants context.

## Recruiter-side personas

### Recruiter
- **Goal:** Build pipelines, screen at speed, schedule efficiently, hit reqs.
- **Tools used:** Talent CRM, AI Recruiter, calendar, ATS integration.
- **Pain:** Repetitive admin, low-quality applications, scheduling drag,
  losing context across many candidates and roles.

### Sourcer
- **Goal:** Find passive candidates, build pipelines for hard-to-fill roles.
- **Pain:** Searching across sources, deduplication, response rates.

### Hiring Manager
- **Goal:** Evaluate shortlists fast; make confident hire/no-hire calls.
- **Pain:** Reviewing CVs, scheduling, signal vs noise, feedback loops.

### Talent Marketer
- **Goal:** Drive qualified pipeline through targeted campaigns and content.
- **Pain:** Content personalization at scale, segment-level performance signal.

### TA Leader / Talent Leader
- **Goal:** Hit hiring plan; measure funnel performance, time-to-hire, diversity.
- **Pain:** Stale reporting, inconsistent signal across recruiters/geos, RoI proof.

## Admin / HR-side personas

### Admin / HR Admin
- **Goal:** Configure tenants, forms, workflows, integrations, governance.
- **Pain:** Configurability vs guardrails; multi-tenant complexity.

### HRIT / Platform Admin
- **Goal:** Keep integrations healthy, identity correct, data flowing.
- **Pain:** Connector drift, sync errors, custom field mapping.

### Compliance / DPO
- **Goal:** Ensure all data handling meets EEOC/OFCCP/GDPR/DPDP/CCPA/SOC2.
- **Pain:** Per-geo policy variance, audit trails, retention controls.

## Persona-selection rule for stories

- **Primary persona** = the user whose job is directly made easier/harder.
- **Secondary persona(s)** = downstream consumers (often Recruiter or TA Leader
  for Candidate-side stories, and Admin for any configurable behavior).
- Compliance / DPO is ALWAYS a secondary persona for any story handling PII,
  consent, retention, or analytics.
