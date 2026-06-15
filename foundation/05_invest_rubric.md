# INVEST Rubric (Phenom)

Every story is validated against INVEST before it can be pushed to Jira.

| Letter | Stands for | Phenom-grade check |
|---|---|---|
| **I** | Independent | Story can ship without other unshipped stories. If dependent, dependency story IDs are listed. |
| **N** | Negotiable | Acceptance criteria describe the **what**, not the **how**. UI screens, copy, micro-interactions can move. |
| **V** | Valuable | Job Story explicitly states value to the **named persona** and links to the Initiative outcome metric. |
| **E** | Estimable | Engineer can size in story points / days. No "design TBD" or "research needed" inside the story. |
| **S** | Small | Fits in 1–5 days of one engineer's work. If larger, split. |
| **T** | Testable | Every AC is a Given/When/Then with a verifiable outcome. No subjective "looks great" criteria. |

## Phenom-specific extensions (must also pass)

- **Persona-specific** — primary persona is from the canonical list (`01_personas.md`), not "user".
- **Module-resident** — story is anchored in a named module (`00_taxonomy.md`); cross-module stories list both.
- **Compliance-aware** — if PII / decisioning / analytics / retention is touched, all fields in `03_compliance.md` are populated.
- **NFR-complete** — all six NFR sub-fields (`04_story_format.md`) populated, none "TBD" without justification.
- **Analytics-instrumented** — events named, properties listed, dashboard linked or marked new.
- **Integration-listed** — Workday/SAP SF/Greenhouse/Oracle touchpoints listed where relevant.

## Scoring

Each story gets an INVEST score 0–6 (one per letter) plus a 0–6 Phenom-extension score.

- **Pass to Jira:** INVEST = 6/6 AND Phenom extensions ≥ 5/6.
- **Block + redraft:** INVEST < 6 OR Phenom extensions < 5.

The score is shown to the PM at review time. PMs can override with a comment
that becomes a reviewer-visible note in Jira.

## Common failure modes (caught at validation)

1. "As a user…" → fails Persona-specific.
2. AC like "looks intuitive" → fails T (Testable).
3. Missing unhappy path AC → fails T.
4. PII touched but Compliance section empty → fails Compliance-aware.
5. Story spans 2 weeks of work → fails S (Small). Skill auto-splits and retries.
6. Two stories with circular dependency → fails I (Independent). Skill flags and re-orders.
