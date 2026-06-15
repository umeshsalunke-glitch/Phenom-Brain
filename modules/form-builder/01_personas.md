# Form Builder — Persona Map

Use these personas in Form Builder stories. Always pick a **primary** from
this list (not "user").

## Primary candidate-side personas

### Candidate (external)
- **Goals when in a form:** complete with minimum friction; resume on a
  different device; trust the brand; understand what data is collected and why.
- **Behaviors:** 70% mobile; ~40% abandon if form > 4 steps or > 6 mins;
  ~60% drop on file-upload step on slow connections; high sensitivity to
  perceived bias.
- **Top complaints from support:** "Form lost my progress", "field forced
  me to enter data I'd already provided", "couldn't upload my CV on mobile",
  "didn't know what would happen with my data".

### Internal Candidate
- **Goals:** Discover & apply internally fast; minimize visibility risk;
  re-use existing employee record.
- **Pain:** Forms don't pre-fill from HRIS; "are my answers visible to my
  current manager?" uncertainty.

## Primary recruiter-side personas

### Recruiter
- **Goal:** Get high-quality applicants without re-asking known fields; see
  segment-level form performance to fix high-drop forms.
- **Pain:** Forms feel "owned by Admin"; recruiter can't iterate on copy or
  order without filing a ticket.

### TA Leader
- **Goal:** Hit hiring plan; reduce candidate drop; prove form changes drive
  funnel improvements.
- **Pain:** "I don't know which form changes worked"; analytics is shallow.

### Talent Marketer
- **Goal:** Maximize qualified applicants per campaign; A/B test landing-page-
  to-form flow.
- **Pain:** Form performance reporting is disconnected from campaign reporting.

## Primary admin-side personas

### Admin (Form Owner)
- **Goals:** Build / clone / version forms across tenants and sub-tenants;
  enforce per-geo policy; localize copy.
- **Pain:** Conditional logic editor is too text-rule heavy; per-geo policy
  is implicit; preview-on-mobile is awkward; versioning is shallow.

### HRIT
- **Goals:** Keep ATS write contracts stable when forms change; manage field-
  to-ATS-field mapping; audit changes.
- **Pain:** Field map breakage when admin adds custom fields; lack of impact
  preview before publish.

## Secondary personas (commonly cited in Form Builder stories)

- **Compliance / DPO** — for any PII / consent / decisioning field.
- **Hiring Manager** — secondary, since forms feed candidate profiles they
  read later.
- **Phenom Engineering / SRE** — when changes affect latency budgets.

## Persona-selection heuristic for Form Analytics stories

| Story theme | Primary persona | Secondary persona |
|---|---|---|
| Reduce candidate drop-off | Candidate | Recruiter, TA Leader |
| Field-level drop analytics | TA Leader | Recruiter, Talent Marketer |
| Form A/B testing | Recruiter | TA Leader, Talent Marketer |
| Save & resume cross-device | Candidate | Admin, HRIT |
| Per-geo policy templates | Admin | Compliance/DPO, HRIT |
| Predictive form recommendations | TA Leader | Recruiter, Phenom AI Core team |
