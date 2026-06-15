# Past Epics — Delivered Work Index

## Purpose
Index of delivered epics with brief summary and outcome.
AI uses this to:
- Avoid generating duplicate work
- Reference how similar problems were solved before
- Show historical context when explaining decisions

## Format
```
## EPIC-[ID]: [Title]
**Quarter:** Q[X]-[YY]
**Status:** Delivered / Cancelled / Partially Delivered
**Module:** Form Builder / CRM / etc.
**Summary:** One line — what was built
**Outcome:** Business impact or key metric
**Key stories:** STORY-[ID], STORY-[ID]
**Lessons:** What we learned from building this
```

---

## Epic Index

*(Populate as epics are delivered. Add a new entry each sprint-end.)*

---

## Example Entry (Template)

## EPIC-001: Multi-Step Form Builder
**Quarter:** Q4-25
**Status:** Delivered
**Module:** Form Builder
**Summary:** Enabled recruiters to build multi-page application forms with step navigation and progress indicators
**Outcome:** 23% increase in application completion rate for customers using multi-step
**Key stories:** STORY-101, STORY-102, STORY-103, STORY-104
**Lessons:** Step validation logic was underestimated — needed 1 extra sprint. Future multi-step features should include validation scope in estimates.

---

## Tip for AI
When generating new stories, check this file first:
- "Has something similar been built before?"
- "Are we extending an existing epic or creating a new one?"
- "What did we learn from the previous implementation?"
