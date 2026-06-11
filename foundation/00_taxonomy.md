# Phenom Product Taxonomy

Phenom is an **Intelligent Talent Experience Platform** — an AI-powered system
that connects candidates, employees, recruiters, managers and HR teams across
the talent lifecycle. Core brand promise: **hyper-personalization at every
touchpoint**, powered by Phenom AI.

## Experience modules (top level)

| Module | Primary user | What it does |
|---|---|---|
| **Candidate Experience** | Candidate | AI-powered career site, chatbot, job recommendations, content management, event registration. |
| **Employee Experience** | Employee | Internal talent marketplace — career pathing, gigs, mentoring, ERGs, internal mobility. |
| **Recruiter Experience** | Recruiter | Talent CRM, campaigns, SMS, automated scheduling, screening, AI-assisted sourcing. |
| **Manager Experience** | Hiring Manager | Collaboration, candidate review, decision tooling, analytics. |
| **Talent Marketer Experience** | Talent Marketer | Personalized content + campaign engagement, segmentation. |
| **Talent Leader Experience** | TA Leader | Pipeline analytics, performance insights, funnel reporting. |
| **HR / HRIT Experience** | HRIT | Tech infrastructure, integrations, configuration, governance. |

## Cross-cutting capabilities (referenced from every module)

- **Phenom AI Core** — fit scoring, recommendations, generative content, embeddings.
- **Form Builder** — drag-and-drop builder for any candidate / employee form (JAF, screening, events, internal mobility).
- **Form Analytics** — sub-capability of Form Builder: completion, drop-off, field-level analytics.
- **Conversational Assistant (Chatbot)** — text + voice, candidate and recruiter.
- **Integrations Hub** — ATS/HRIS/CRM/calendar connectors.
- **Identity & SSO** — SAML, OIDC, MFA.
- **Tenancy & Localization** — multi-tenant, multi-locale, multi-geo.

## Glossary of canonical names (use these exactly in stories)

- **JAF** — Job Application Form (candidate-facing apply flow).
- **CRM** — Talent CRM (recruiter pipeline tool).
- **CMS** — Phenom CMS (content management for career site).
- **AI Recruiter** — recruiter copilot inside Recruiter Experience.
- **Phenom AI** — the platform-wide AI layer (do not say "our AI" or "ChatGPT").
- **Fit Score** — Phenom AI's candidate-job match score.
- **HVH** — High-Volume Hiring (sub-product / configuration).
- **Career Site** — public-facing site under Candidate Experience.

## Naming rules for stories

1. Always reference modules by the names above. Never say "ATS module".
2. Always reference Phenom AI capabilities by capability name (Fit Score,
   Conversational Assistant), never generic "AI" or "chatbot".
3. Cross-module touchpoints must list both modules explicitly
   (e.g. *Form Builder ↔ Candidate Experience*).
