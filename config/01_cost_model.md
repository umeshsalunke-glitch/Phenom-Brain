# Cost Model — Token Optimization Strategy

## The Problem
Naive AI usage = paste all context every time = expensive.

```
78 files × 500 tokens = 39,000 tokens/request
At $3/million tokens = $0.12/request
10 requests/day × 20 PMs = $24/day = $8,760/year
```

The Brain solves this with 3 cost controls.

---

## Cost Control 1: Smart Loading (Routing)
Only load files relevant to the current task. See `config/00_routing.md`.

```
Without smart loading:  39,000 tokens/request
With smart loading:      9,000 tokens/request  (77% cheaper)
```

---

## Cost Control 2: Prompt Caching (Anthropic)
Foundation files are stable — cache them at the LLM provider level.
Cached tokens cost ~90% less than fresh tokens.

**What to cache:**
- foundation/00_taxonomy.md
- foundation/04_story_format.md
- foundation/05_invest_rubric.md
- skills/creation/story_skill.md (for story-heavy days)

**How caching works:**
- First call: foundation files sent fresh (~3,000 tokens, full cost)
- All subsequent calls same day: foundation served from cache (~90% discount)
- Cache TTL: 5 minutes (Anthropic) — refreshed automatically if you keep working

```
Day 1, Call 1:  3,000 tokens fresh + 6,000 routed = $0.03
Day 1, Call 2+: 300 tokens cached + 6,000 routed  = $0.02
```

---

## Cost Control 3: Append, Not Rewrite
When updating Brain files, always append new information rather than rewriting the full file.

```
Bad:  Rewrite full ticket_themes.md every week = 5,000 tokens
Good: Append new themes only                   = 300 tokens
```

---

## Cost Per Task (Target)

| Task | Target Token Cost | Target $ Cost |
|------|------------------|---------------|
| Story generation (1 epic + 3 stories) | ~9,000 tokens | ~$0.03 |
| Quick stakeholder reply | ~3,000 tokens | ~$0.01 |
| Monthly delivery report | ~12,000 tokens | ~$0.04 |
| RCA from support tickets | ~10,000 tokens | ~$0.03 |
| Daily intelligence digest | ~8,000 tokens | ~$0.02 |

---

## Annual Cost Estimate

| Scenario | Daily Requests | Annual Cost |
|----------|---------------|-------------|
| 1 PM, 5 tasks/day | 5 | ~$50/year |
| 5 PMs, 5 tasks/day each | 25 | ~$250/year |
| 20 PMs, 5 tasks/day each | 100 | ~$1,000/year |

**Compare: 1 PM saves 10 hrs/week. At $50/hr loaded cost = $26,000/year saved.**
**ROI: 26x per PM.**

---

## Jira Workflow — Token-Optimized Creation Protocol

Learned from session on 2026-05-28: creating 3 Jira issues cost ~$1.60 due to avoidable metadata fetches and failed creation retries.

**Required sequence for all future Jira issue creation:**

| Step | Action | API Calls |
|------|--------|-----------|
| 1 | Search for 1 recent existing issue of the same type in the target project; extract all custom field IDs and allowed values from the response | 1 |
| 2 | Identify all required fields and their valid values in one pass — do not call getJiraIssueTypeMetaWithFields | 0 |
| 3 | Create all issues (Epic + Stories) in parallel in one batch | N (parallel) |
| 4 | Run a parallel editJiraIssue batch to set all descriptions (PHEM project templates overwrite create-time descriptions) | N (parallel) |
| **Total** | | **2 + N parallel creates + N parallel edits** |

**Never do:**
- Fetch full issue type metadata files (these are 300–400 KB and cost ~$0.30 each in tokens)
- Make trial-and-error create calls to discover missing required fields
- Create issues sequentially when they can be created in parallel

**PHEM project cached field map (as of 2026-05-28):**

| Field | Custom Field ID | Common Value Used |
|-------|----------------|-------------------|
| Product Experience : Product (cascading) | customfield_15211 | Parent: 20641 (Integration Experience), Child: 32503 (FS Forms - Apply Platform) |
| Priority | customfield_15212 | 20682 (P2) |
| Theme | customfield_15215 | 50234 (Customer Retention Bet), 50235 (Revenue Bet) |
| Initiative Type | customfield_15216 | 20693 (New Feature) |
| Release Note Candidate | customfield_15217 | 20694 (YES - Advertise Externally) |
| How to Enable | customfield_15218 | 30075 (By Request - Product Maturing / CSM Consult) |
| Feature Flag Available | customfield_15427 | 27986 (YES) |
| Fix Versions | fixVersions | id: 30711 (OffCycle-2026) |

---

## Phase 2: Vector DB Cost Impact
When we add Vector DB (Approach 3), only the most relevant file chunks are loaded — not full files. This further reduces tokens by 30–50% for large Brains (10+ modules).
