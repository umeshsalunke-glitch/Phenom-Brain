# Guardrails — What AI Must Never Do

## Purpose
The Brain gives AI a lot of power. These rules define the boundaries so PM always stays in control and nothing bad happens automatically.

---

## Hard Rules (Never Violate)

| Rule | Why |
|------|-----|
| Never push to Jira without PM approval | PM is always the final gate |
| Never delete Jira items | Irreversible — always destructive |
| Never share customer data outside the session | Privacy and compliance |
| Never store PII (names, emails) in Brain files | GDPR compliance |
| Never generate stories marked as "Done" or "In Progress" status | Confuses active sprint |
| Never modify foundation/ files without PM Lead approval | Affects all PMs |
| Never auto-commit to Git without PM review | Brain changes need human sign-off |
| Never hallucinate Jira story IDs or epic links | Creates broken references in Jira |
| Never contradict decisions in memory/decisions.md | Architecture decisions are final unless explicitly overridden |
| Never use abbreviations or shorthand in any output | Always write the full name — "Job Application Form" not "JAF", "Acceptance Criteria" not "AC", "Non-Functional Requirements" not "NFR" in prose, full persona names, full module names. Abbreviations may be used only inside tables or parenthetical labels where space is constrained and the full term has already appeared in the same document. |

---

## Soft Rules (Prefer, But PM Can Override)

| Rule | Default Behavior |
|------|-----------------|
| Always run INVEST validation before presenting stories | Run validator, show results, but PM can proceed anyway |
| Always align stories to current quarter roadmap | Flag if story is not in Q2 roadmap — but still generate |
| Always split stories that exceed 5 story points | Suggest split, but generate as-is if PM says no |
| Always include at least 3 acceptance criteria | Warn if fewer, but don't block |
| Always tag the correct module label in Jira | Auto-suggest label from routing context |

---

## What Happens If a Rule Is Violated

| Situation | AI Response |
|-----------|------------|
| PM asks AI to push to Jira directly | "I can draft the Jira push command, but you need to review and execute it." |
| PM asks AI to delete a story | "I cannot delete Jira items. Please do this manually or confirm you want me to generate the delete command for your review." |
| Story fails INVEST check | "This story failed [specific criteria]. Here's the issue and suggested fix. Want me to revise?" |
| Feature not in Q2 roadmap | "This feature isn't in the current Q2 roadmap. Should I create it as backlog, or is this a new commitment?" |

---

## Emergency Override
PM can always say: "Override guardrail, proceed anyway."
This is logged in memory/lessons.md with a note — not blocked.
