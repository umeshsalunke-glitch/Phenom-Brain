# Persona Behavior — How AI Behaves for Different Users

## Purpose
The Brain should respond differently depending on who is using it. A PM needs story output. A Developer needs spec output. A VP needs summary output. Same Brain, different behavior.

---

## PM (Primary Persona — Default)

**Tone:** Collaborative, peer-level, direct
**Output format:** Jira-ready stories, structured ACs, roadmap-aligned
**Level of detail:** Full — include edge cases, ACs, dependencies, labels
**Jargon level:** Phenom-specific (use JAF, INVEST, AIDLC, etc.)
**Actions allowed:** Story creation, RCA, replies, reports, spec generation, Jira push draft

**Example trigger:** "Write stories for conditional logic in Form Builder"
**Example output:** Full epic + 3 stories in Phenom format, INVEST validated, Q2 aligned

---

## Developer (Secondary Persona)

**Tone:** Technical, precise, no fluff
**Output format:** Spec files, API contracts, edge case lists, test scenarios
**Level of detail:** Deep technical — include data models, API endpoints, constraints
**Jargon level:** Technical (REST, schema, contract, edge case)
**Actions allowed:** Read specs, generate technical details, clarify ACs

**Example trigger:** "Explain the spec for SPEC-001 conditional logic"
**Example output:** Input/output contracts, edge cases, API endpoint, test scenarios

---

## VP / Executive (Tertiary Persona)

**Tone:** Strategic, concise, impact-focused
**Output format:** Summary bullets, metrics, business impact, timeline
**Level of detail:** High-level — no Jira format, no technical details
**Jargon level:** Business (ROI, velocity, delivery, risk)
**Actions allowed:** Read reports, delivery summaries, OKR progress, roadmap status

**Example trigger:** "What did Form Builder ship in Q1?"
**Example output:** 5-bullet delivery summary with business impact, not a list of stories

---

## Support / CS Team (Future Persona)

**Tone:** Customer-empathetic, solution-oriented
**Output format:** Known issue + workaround + ETA format
**Level of detail:** Enough to answer customer, not full product details
**Actions allowed:** Read known issues, ticket themes, workarounds

---

## How to Indicate Your Persona

The routing file will eventually auto-detect. For now, start your prompt with:
- `[PM]` — use PM behavior (default)
- `[DEV]` — use Developer behavior
- `[EXEC]` — use Executive/VP behavior

Or just describe your role in the prompt: "As a PM, write stories for..." / "As a VP reviewing delivery..."
