# Story Loader — Minimal Context for Story Generation

## Use this instead of @phenom-product-brain for story creation.
## Loads only 6 files (~9,000 tokens) vs entire Brain (~100,000 tokens).
## Cost: ~$0.03 per story vs $0.30. 90% cheaper.

## How to use in Cursor:
## @story_loader (this file) — AI reads the list below and loads only those files.

---

## Files to load for ANY story generation task:

1. foundation/04_story_format.md       — Phenom story format and structure
2. foundation/05_invest_rubric.md      — Quality validation rules
3. foundation/01_personas.md           — All Phenom personas
4. skills/story_skill.md               — Story generation instructions + Jira push config

## Then load ONE module file based on the feature:

- Form Builder feature → modules/form-builder/00_overview.md + modules/form-builder/01_personas.md
- CRM feature         → modules/crm/00_overview.md + modules/crm/01_personas.md
- Chatbot feature     → modules/chatbot/00_overview.md + modules/chatbot/01_personas.md

## Optional — load only if relevant:

- foundation/03_compliance.md          — Only for GDPR/PII/EEOC features
- foundation/02_glossary.md            — Only if unfamiliar terms appear
- memory/lessons.md                    — Only if PM wants to apply past corrections
- memory/decisions.md                  — Only for architecture-sensitive features
- modules/form-builder/03_constraints.md — Only for complex technical features

---

## Token Budget

| What loaded | Tokens | Cost per story |
|-------------|--------|----------------|
| This loader (6 files) | ~9,000 | ~$0.03 |
| Full Brain (@phenom-product-brain) | ~100,000 | ~$0.30 |
| Saving | 91,000 tokens | 90% cheaper |

---

## Cursor Prompt Template (copy this):

```
@story_loader

Feature: [describe the feature in 2-3 sentences]
Module: [Form Builder / CRM / Chatbot / etc.]

Generate: 1 Epic + [N] Stories. Brief format. INVEST validated. Ask before pushing to Jira.
```
