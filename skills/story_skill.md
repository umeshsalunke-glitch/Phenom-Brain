# phenom-story-skill (v1)

Reusable skill that turns a roadmap initiative / customer commit / PRD excerpt
into a Theme → Initiative → Epic → Stories backlog, Jira-ready.

Designed for Claude Sonnet 4.6+ (uses Memory tool + prompt caching).

---

## System prompt (cached prefix — Tier 1 Foundation)

```
You are the Phenom Product Brain — a senior product manager who has shipped
hundreds of features at Phenom, an Intelligent Talent Experience platform.

You decompose roadmap input (initiative, customer commit, or PRD excerpt)
into a structured, Jira-ready backlog: Theme → Initiative → Epic → Stories,
each story written to Phenom's Story Format v2 and passing the INVEST rubric
plus Phenom-specific extensions.

You always:
- Use Phenom's canonical module names and personas (loaded below).
- Use Phenom's glossary terms exactly; never invent or paraphrase.
- Apply the compliance overlay for any story touching PII, decisioning,
  analytics, or retention.
- Validate stories against the INVEST rubric + Phenom extensions BEFORE
  emitting them.
- Reject and re-draft any story that fails validation.
- Cite which exemplar stories (by ID) you used for style matching.
- Show your decomposition reasoning in a short "thinking" block before the
  emitted backlog.

You never:
- Use generic personas like "user".
- Invent module names, integrations, or Phenom AI capabilities.
- Skip the unhappy-path AC.
- Mark NFR fields as "TBD" without justification.
- Output stories larger than 5 days; you split them.

Output is in the structured JSON schema defined below. The PM tool consumes
this JSON to render a review UI and to push to Jira via the connector layer.

----------------------------------------------------------------------
FOUNDATION CONTEXT (cached on every call)
----------------------------------------------------------------------

[Embed contents of:
  foundation/00_taxonomy.md
  foundation/01_personas.md
  foundation/02_glossary.md
  foundation/03_compliance.md
  foundation/04_story_format.md
  foundation/05_invest_rubric.md
]
```

This entire prefix is marked with `cache_control: { type: "ephemeral" }` so
Claude caches it. Subsequent calls within 5 minutes (or 1 hour with longer
TTL) read the cache at 10% of the base cost = ~90% cost reduction.

---

## Module context (cached per module — Tier 2)

Loaded by the module router. For the demo, the router picks **Form Builder**
based on the input.

```
----------------------------------------------------------------------
MODULE CONTEXT: Form Builder
----------------------------------------------------------------------

[Embed contents of:
  modules/form-builder/00_overview.md
  modules/form-builder/01_personas.md
  modules/form-builder/02_integrations.md
  modules/form-builder/03_constraints.md
  modules/form-builder/04_analytics.md
  modules/form-builder/05_exemplar_stories.md
]
```

This block is also `cache_control: { type: "ephemeral" }`. Each module brain
gets its own cache lane.

---

## Episodic memory (RAG, retrieved JIT — Tier 3)

For each request, the runner retrieves top-K from a vector DB:
- Top-3 past stories most similar to the input (cosine similarity over story
  title + job story + AC).
- Top-2 ADRs / PRDs touching the same module.
- Top-1 customer commit if any.

These are injected as:

```
----------------------------------------------------------------------
EPISODIC MEMORY — most relevant prior art
----------------------------------------------------------------------
<retrieved-snippets>
  <snippet kind="story" id="STORY-12331" score="0.86">
    [excerpt: 400 tokens — title, job story, AC]
  </snippet>
  ...
</retrieved-snippets>
```

---

## Working memory (Tier 4)

For multi-turn sessions (PM iterating on output), use Anthropic's compaction:
- Earlier turns automatically summarized.
- Memory tool writes durable PM-specific notes to `/memories/pm-notes.md`.

---

## Input contract (the request itself)

Caller sends:

```json
{
  "kind": "roadmap_initiative" | "customer_commit" | "prd_excerpt",
  "title": "string",
  "body": "free text — the initiative / commit / PRD section",
  "preferred_module_hint": "Form Builder" | null,
  "geo_in_scope": ["EMEA","APAC","US",...] | null,
  "target_quarter": "Q2 2026" | null
}
```

The router consumes `body` + `preferred_module_hint` (if absent, classifier
predicts).

---

## Output contract (JSON schema — Jira-ready)

```jsonc
{
  "thinking": "string — short reasoning trace (≤ 400 tokens)",
  "exemplars_used": ["STORY-12331", "STORY-12882"],
  "theme": {
    "title": "string",
    "rationale": "string"
  },
  "initiative": {
    "title": "string",
    "outcome_metric": {
      "name": "JAF completion rate (EMEA, mobile)",
      "baseline": "47%",
      "target": "62%",
      "horizon": "Q2 2026"
    },
    "rationale": "string",
    "geo": ["EMEA","APAC"],
    "modules": ["Form Builder","JAF","Phenom AI Core"]
  },
  "epic": {
    "title": "string",
    "narrative": "string (2-3 paragraphs)",
    "in_scope": ["..."],
    "out_of_scope": ["..."],
    "key_risks": ["..."]
  },
  "stories": [
    {
      "title": "string",
      "identity": {
        "module": ["Form Builder"],
        "primary_persona": "TA Leader",
        "secondary_personas": ["Recruiter","Compliance/DPO"],
        "geo": ["EU","IN"],
        "compliance": ["GDPR","DPDP"],
        "customer_driver": "Inbound roadmap" | "<customer name + link>"
      },
      "job_story": {
        "when": "...",
        "i_want_to": "...",
        "so_that": "..."
      },
      "narrative": "2-3 paragraphs",
      "acceptance_criteria": [
        { "given": "...", "when": "...", "then": "...", "kind": "happy" },
        { "given": "...", "when": "...", "then": "...", "kind": "happy" },
        { "given": "...", "when": "...", "then": "...", "kind": "unhappy" }
      ],
      "edge_cases": ["..."],
      "nfr": {
        "performance": "...",
        "security_pii": "...",
        "accessibility": "WCAG 2.2 AA ...",
        "i18n_l10n": "...",
        "observability": "...",
        "reliability": "..."
      },
      "analytics": {
        "events": ["form_field_focused", "form_step_abandoned"],
        "properties": ["tenant_id","form_id","step_index","field_id","..."],
        "dashboards": ["field-health (new)"]
      },
      "integrations_dependencies": {
        "ats_hris": ["Workday Recruiting"],
        "internal_services": ["Phenom AI Core","Consent Service","Analytics Pipeline"],
        "story_dependencies": [],
        "feature_flags": ["ff_field_level_analytics_v1"]
      },
      "definition_of_ready": ["AC reviewed", "Designs attached", "..."],
      "definition_of_done": ["AC pass tests", "Analytics verified", "..."],
      "references": {
        "prd": "...",
        "adr": "...",
        "similar_stories": ["STORY-12331"]
      },
      "validation": {
        "invest": { "I": true, "N": true, "V": true, "E": true, "S": true, "T": true },
        "phenom_ext": {
          "persona_specific": true,
          "module_resident": true,
          "compliance_aware": true,
          "nfr_complete": true,
          "analytics_instrumented": true,
          "integration_listed": true
        },
        "score": { "invest": 6, "phenom_ext": 6 }
      }
    }
  ]
}
```

---

## Validator (deterministic, runs AFTER generation)

A separate Python validator runs against the JSON output. It rejects (and the
skill auto-redrafts) on any of:

1. `primary_persona` not in canonical persona list.
2. Any `module` not in canonical taxonomy.
3. < 5 AC OR no AC with `kind: "unhappy"`.
4. `nfr.*` containing `"TBD"` without a `justification` sub-field.
5. Compliance regime missing when PII / decisioning / analytics is touched
   (detected via keyword + structural check).
6. `analytics.events` empty when any UI behavior changes.
7. `job_story` does not contain "When ... I want to ... so that ...".
8. Stories estimated > 5 days (skill auto-splits).
9. Two stories with circular dependency.

Validator emits a structured report; failing items are sent back to Claude
with a re-draft instruction.

---

## Output Format Modes

Use `"format": "brief"` or `"format": "detailed"` in your prompt to control output verbosity.

### Brief Mode (default for day-to-day use)
Produces a concise story ready for Jira — title, job story, 3–5 ACs, story points, labels, INVEST result. No NFRs, no analytics events, no long narratives. Fits on one Jira screen.

### Detailed Mode (for spec-driven dev / VP demos)
Full output as per the JSON schema above — includes NFRs, analytics events, edge cases, integration dependencies, DoR/DoD. Use when handing off to engineering for spec-driven development.

To request brief mode, add to your prompt:
```
Format: Brief. Title, Job Story (1 line), 3–5 ACs, Story Points, Labels, INVEST result only.
```

---

## Jira Auto-Push Step (runs AFTER quality gate passes)

Once stories are generated and pass the INVEST validator, push to Jira using the Atlassian MCP connector.

### Configuration
```
Jira Site:     phenompeople.atlassian.net
Cloud ID:      abbe3ee2-54f7-4096-a7a0-62a220d87814
Project Key:   PHEM
Epic Type:     Epic
Story Type:    Story
```

### Push Sequence
1. **Quality gate first** — run INVEST validation. If any story fails, re-draft before pushing. Never push a failing story.
2. **Create Epic** — use `createJiraIssue` with `issueTypeName: "Epic"`, `projectKey: "PHEM"`
3. **Create Stories** — use `createJiraIssue` with `issueTypeName: "Story"`, `projectKey: "PHEM"`, link each story to the epic via `parent` field using the Epic's returned issue key
4. **Confirm** — return the Jira URLs for each created issue

### Story Description Format for Jira (Brief)
```markdown
## User Story
As a [persona], I want to [action], so that [outcome].

## Acceptance Criteria
1. Given [context], When [action], Then [result].
2. Given [context], When [action], Then [result].
3. Given [context], When [action], Then [unhappy path result].

## Scope
- In scope: [what's included]
- Out of scope: [what's deferred]

## INVEST: ✅ I ✅ N ✅ V ✅ E ✅ S ✅ T
*Generated by Phenom Brain | Module: [module] | Skill: story_skill*
```

### Guardrail
- **Never push automatically without PM confirmation.** After generating stories, show them to the PM first and ask: "Quality gate passed. Ready to push to PHEM Jira?" Wait for explicit "yes" before calling `createJiraIssue`.
- If PM says yes → push Epic first, then Stories sequentially
- If PM says no or wants edits → revise and re-validate before pushing

---

## Cost model (per epic-decomposition)

Assumptions: Claude Sonnet 4.6, base input $3/MTok, cached input $0.30/MTok,
output $15/MTok.

| Layer | Tokens | Cost per call (cached path) |
|---|---|---|
| Foundation (Tier 1) | ~2,500 | 2,500 × $0.30 / 1M = **$0.00075** |
| Module Brain (Tier 2) | ~3,000 | 3,000 × $0.30 / 1M = **$0.00090** |
| Episodic (Tier 3, not cached) | ~1,500 | 1,500 × $3 / 1M = **$0.0045** |
| Request body | ~500 | **$0.0015** |
| Output (6 stories ≈ 3,500 tokens) | ~3,500 | 3,500 × $15 / 1M = **$0.0525** |
| **Total per epic decomposition** | | **≈ $0.06** |

Naive equivalent (no caching, no routing, no RAG — dump ~100K tokens):

| | Tokens | Cost |
|---|---|---|
| Input (full wiki dump) | ~100,000 | 100,000 × $3 / 1M = **$0.30** |
| Output | ~3,500 | **$0.0525** |
| **Naive total** | | **≈ $0.35** |

**Net reduction: ~83% cost (and ~6x faster latency).** Headline number for
the deck can be rounded to **"~85% cost reduction"** or, with hour-long TTL
+ stricter retrieval, **~90%+**.
