# Routing Rules — What to Load for Each Request

## Purpose
Instead of loading all Brain files for every prompt (expensive), this file tells Cursor which files to load based on what the PM is asking. Smart routing = 77% cheaper token usage.

---

## Always Load (Foundation — Cached)
These files are loaded for EVERY request. They are stable and get cached by the LLM provider (Anthropic prompt caching), so they cost near-zero after the first call.

```
foundation/00_taxonomy.md
foundation/01_personas.md
foundation/04_story_format.md
foundation/05_invest_rubric.md
```

---

## Module Routing — Load Based on Product Mentioned

| If request mentions... | Load this module |
|------------------------|-----------------|
| "Form Builder", "JAF", "form", "conditional logic", "field" | modules/form-builder/core/ |
| "CRM", "candidate relationship", "pipeline" | modules/crm/core/ |
| "Chatbot", "conversational", "bot" | modules/chatbot/core/ |
| "HRM", "HR module", "employee" | modules/hrm/core/ |
| "Workflow", "automation", "trigger" | modules/workflow/core/ |
| Multiple modules mentioned | Load all relevant module cores |

---

## Skill Routing — Load Based on Task Type

| If request mentions... | Load this skill |
|------------------------|----------------|
| "story", "epic", "write stories", "create stories" | skills/creation/story_skill.md |
| "spec", "specification", "AIDLC", "Kiro" | skills/creation/spec_skill.md |
| "PRD", "requirements document", "product doc" | skills/creation/prd_skill.md |
| "ticket", "bug", "root cause", "RCA" | skills/analysis/rca_skill.md |
| "feedback", "customer feedback", "themes" | skills/analysis/feedback_skill.md |
| "reply", "respond", "stakeholder", "Slack" | skills/communication/reply_skill.md |
| "report", "delivery summary", "leadership" | skills/reporting/report_skill.md |
| "sprint", "blocker", "health", "capacity" | skills/planning/sprint_plan_skill.md |
| "intelligence", "market", "competitor", "daily" | skills/reporting/intelligence_skill.md |

---

## Context Routing — Load Based on Scope

| If request mentions... | Also load |
|------------------------|-----------|
| "Q2", "roadmap", "this quarter" | modules/[name]/inputs/roadmap/current_quarter.md |
| "customer", "commit", "committed feature" | modules/[name]/inputs/customer/active_commits.md |
| "support ticket", "issue", "complaint" | modules/[name]/inputs/support/ticket_themes.md |
| "past story", "similar story", "historical" | memory/past_epics.md |
| "decision", "why did we", "rationale" | memory/decisions.md |

---

## What to NEVER Load (Unless Explicitly Requested)
- All module files at once (too expensive)
- memory/ files for routine story creation (not needed)
- specs/ folder (output-only, not context)
- foundation/03_compliance.md (only load for compliance-sensitive features)

---

## Cross-Module Requests
If a feature spans multiple modules (e.g., "sync candidate data between Form Builder and CRM"):
1. Load foundation/ (always)
2. Load core/ for EACH mentioned module
3. Load skills/creation/story_skill.md
4. Generate stories with dependency tags between modules
