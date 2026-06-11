# Phenom Brain — Master Guide

## What Is This?

The Phenom Brain is a **context layer** — a folder of markdown files that makes any AI tool behave like a senior Phenom PM who has been here for 3 years.

Instead of explaining Phenom every time you open ChatGPT or Claude, you load the Brain once. AI instantly knows your product, your personas, your formats, your rules — and acts accordingly.

**Inspired by:** Andrej Karpathy's "LLM Wiki" concept — the idea that teams should maintain a curated, version-controlled knowledge base that grounds LLMs in organization-specific context, reducing hallucination and dramatically improving output relevance.

---

## The Problem This Solves

| Without Brain | With Brain |
|--------------|------------|
| Re-explain Phenom every session (20–30 min) | AI already knows Phenom |
| Generic stories in wrong format | Phenom-formatted stories, first time |
| No Jira/Slack access | MCP connectors provide live data |
| No quality validation | Automatic INVEST + Phenom rules check |
| Every PM builds their own prompts | One shared system, all PMs benefit |
| Token cost explodes with context | Smart loading = 77% cheaper |

---

## Three Layers of the Framework

```
┌─────────────────────────────────────────────────────────┐
│  LAYER 3: SKILLS  (task recipes — story, RCA, reply…)  │
├─────────────────────────────────────────────────────────┤
│  LAYER 2: CONNECTORS  (MCP — Jira, Slack, Confluence)  │
├─────────────────────────────────────────────────────────┤
│  LAYER 1: BRAIN  (context — this folder of .md files)  │
└─────────────────────────────────────────────────────────┘
```

---

## Folder Structure

```
phenom-brain/
├── 00_README.md                  ← You are here
├── foundation/                   ← Phenom-wide knowledge (shared by all PMs)
│   ├── 00_taxonomy.md
│   ├── 01_personas.md
│   ├── 02_glossary.md
│   ├── 03_compliance.md
│   ├── 04_story_format.md
│   └── 05_invest_rubric.md
├── modules/                      ← One folder per product module
│   └── [module-name]/
│       ├── core/                 ← What the module is, who uses it, constraints
│       ├── quality/              ← Gold standard stories, anti-patterns
│       ├── inputs/               ← Roadmap, customer commits, meeting notes
│       └── research/             ← Market trends, competitor analysis
├── skills/                       ← Task recipes (one per PM job)
│   ├── creation/                 ← story, spec, epic, prd
│   ├── analysis/                 ← rca, feedback, sprint health
│   ├── communication/            ← reply, escalation, announcement
│   ├── reporting/                ← intelligence, delivery report, OKR
│   └── planning/                 ← sprint plan, roadmap, estimation
├── specs/                        ← AI-generated machine-readable specs (AIDLC output)
├── memory/                       ← Brain learns over time
│   ├── lessons.md
│   ├── decisions.md
│   └── past_epics.md
└── config/                       ← How the Brain operates
    ├── 00_routing.md
    ├── 01_cost_model.md
    ├── 02_guardrails.md
    ├── 03_persona_behavior.md
    ├── 04_update_schedule.md
    ├── 05_ownership_map.md
    ├── 06_quality_checklist.md
    ├── 07_success_metrics.md
    ├── 08_failure_modes.md
    ├── 09_privacy_security.md
    └── 10_tool_compatibility.md
```

---

## How to Use the Brain

### In Cursor (Primary Tool)
1. Open Cursor
2. Add `phenom-brain/` folder to context (`@phenom-brain`)
3. Run a skill: `"Using the Phenom Brain, write stories for [feature]. Align to Q2 roadmap."`
4. Brain auto-routes to the right files — you don't need to specify which ones
5. Review output → approve → push to Jira via MCP

### In Claude.ai Projects (Secondary)
1. Go to Claude.ai → Projects → Create New Project
2. Upload `foundation/` files + relevant `modules/[name]/core/` files as Project Knowledge
3. Start chatting — Claude now knows Phenom without re-explaining
4. Best for: quick replies, stakeholder drafts, intelligence summaries

### In Kiro (AIDLC / Spec-Driven Dev)
1. Point Kiro at the `specs/` folder
2. Brain's `spec_skill` generates machine-readable specs
3. Kiro reads specs → generates code, tests, API contracts
4. PM = Spec Author. AI = Builder.

---

## Who Owns What

| Layer | Owner | Update Frequency |
|-------|-------|-----------------|
| Foundation | PM Lead | Quarterly |
| Module Core | Module PM | Monthly |
| Module Inputs | Module PM | Weekly (auto-refresh) |
| Skills | PM Lead (shared) | As needed |
| Memory | Auto + PM override | Continuous |
| Config | PM Lead | Quarterly |

---

## Three Solution Approaches (Complexity vs Power)

| Approach | Tool | Setup | Best For |
|----------|------|-------|----------|
| **Approach 1: Claude Projects** | Claude.ai | 1 hour | Quick start, no MCP needed, team sharing |
| **Approach 2: Cursor Brain** ← _We are here_ | Cursor + MCP | 2 days | Full automation, Jira push, live data |
| **Approach 3: Full RAG** | Cursor + Vector DB | 1–2 weeks | 10+ modules, cross-module search |

**Recommendation:** Start with Approach 1 for immediate value. Cursor Brain (Approach 2) for the POC. Vector DB (Approach 3) when you have 5+ modules.

---

## vs Glean and Other Tools

| Tool | What It Does | Why Not Enough |
|------|-------------|---------------|
| Glean | Enterprise search | Finds info, doesn't generate Phenom-formatted output |
| Notion AI | Writes inside Notion | No Jira connector, no custom context, no validators |
| ChatPRD | Generates PRDs | Generic format, no Phenom knowledge |
| Atlassian Intelligence | Basic Jira/Confluence AI | Siloed, no custom brain |
| **Phenom Brain** | Phenom-native, end-to-end | Knows Phenom, connects all tools, validates, learns |

> "Glean helps you find information. The Brain helps you act on it — in Phenom's language, format, and standards."

---

## How the Brain Stays Up to Date

- **Real-time:** New Jira tickets auto-append to `inputs/support/ticket_themes.md`
- **Weekly:** Scheduled agent scans Confluence/Jira changes, updates affected files, sends PM a 5-min review summary
- **Event-triggered:** Confluence page edit → webhook → Brain file draft updated → PM approves
- **Active learning:** Every PM correction to AI output → saved to `memory/lessons.md` → Brain gets smarter

**PM maintenance effort: ~15 min/week**

---

## Cost Model (Why This Is Cheap)

| What | Tokens | Cost/Story |
|------|--------|-----------|
| Without Brain (paste everything) | ~39,000 | ~$0.12 |
| With Brain (smart loading) | ~9,000 | ~$0.03 |
| With Brain + Prompt Caching | ~3,000 fresh | ~$0.01 |

**77–90% cheaper than naive full-context loading.**
