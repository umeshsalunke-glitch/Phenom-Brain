# Update Schedule — How the Brain Stays Fresh

## The Principle
Don't rebuild everything — only update what changed.
Same logic as Git: commit the diff, not the whole repo.

---

## Update Types and Cadence

### Real-Time (Event-Triggered)
| Trigger | File Updated | Method |
|---------|-------------|--------|
| New Jira ticket created | inputs/support/ticket_themes.md | MCP append |
| Jira story moved to Done | memory/past_epics.md | MCP append |
| Confluence page edited | Relevant module/foundation file | Webhook → diff → PR draft |
| PM corrects AI output | memory/lessons.md | Auto-captured |

### Daily (Scheduled — 9am)
| File | What Gets Updated |
|------|------------------|
| inputs/support/ticket_themes.md | New tickets from last 24hrs |
| inputs/customer/feedback_themes.md | New feedback items |

### Weekly (Scheduled — Monday 9am)
| File | What Gets Updated |
|------|------------------|
| inputs/support/ticket_themes.md | Full weekly theme re-cluster |
| modules/[name]/research/00_market_trends.md | News scan, competitor updates |
| memory/past_epics.md | Stories completed in last sprint |

**PM weekly effort:** Review 3–4 file diffs, approve or adjust — ~15 min total.

### Monthly
| File | What Gets Updated |
|------|------------------|
| modules/[name]/core/02_feature_inventory.md | New features shipped |
| memory/decisions.md | Key decisions from past month |
| modules/[name]/inputs/roadmap/current_quarter.md | Roadmap adjustments |

### Quarterly
| File | What Gets Updated |
|------|------------------|
| foundation/ files | Major product or company changes |
| config/ files | Framework refinements |
| modules/[name]/inputs/roadmap/ | New quarter roadmap |

---

## Token Cost of Updates

| Update Type | Tokens Used | Why Low |
|-------------|------------|---------|
| Real-time append | ~300 tokens | Only new item added, not full file rewrite |
| Weekly diff scan | ~2,000–3,000 tokens | Reads diff, not full Confluence page |
| Event-triggered update | ~1,000 tokens | Reads changed section only |

---

## What PM Does vs What Runs Automatically

| Task | Automated | PM Does |
|------|-----------|---------|
| Detect changes in Jira/Confluence | ✅ Auto | — |
| Append new tickets to Brain | ✅ Auto | — |
| Draft updated Brain file | ✅ Auto | — |
| Review + approve weekly summary | — | ✅ 10 min/week |
| Drop meeting notes | — | ✅ 2 min/meeting |
| Narrate key decisions | — | ✅ 5 min as they happen |
| Override incorrect auto-update | — | ✅ Edit file directly |
