# Tool Comparison — Why We Build vs Buy

## The VP's Question: "Why Not Just Use Glean?"

Short answer: **Glean finds information. The Brain acts on it — in Phenom's language, format, and standards.**

---

## Detailed Comparison

| Capability | Glean | Notion AI | ChatPRD | Atlassian Intelligence | **Phenom Brain** |
|-----------|-------|-----------|---------|----------------------|-----------------|
| Searches Phenom data | ✅ Yes | ❌ No | ❌ No | ✅ Partial (Jira/Confluence only) | ✅ Yes (via MCP) |
| Generates Jira-ready stories | ❌ No | ❌ No | ✅ Generic | ❌ No | ✅ Phenom-formatted |
| Knows Phenom's product | ❌ No | ❌ No | ❌ No | ❌ No | ✅ Full module context |
| Uses Phenom personas | ❌ No | ❌ No | ❌ No | ❌ No | ✅ Yes |
| Validates against INVEST | ❌ No | ❌ No | ❌ No | ❌ No | ✅ Auto-validates |
| Pushes to Jira automatically | ❌ No | ❌ No | ❌ No | ⚠️ Limited | ✅ Via MCP |
| Learns from PM corrections | ❌ No | ❌ No | ❌ No | ❌ No | ✅ Active learning |
| Generates machine-readable specs | ❌ No | ❌ No | ❌ No | ❌ No | ✅ AIDLC-ready |
| Works across all AI tools | — | — | — | — | ✅ Tool-agnostic |
| Cost per story generation | N/A | N/A | ~$0.20 | N/A | ~$0.03 |
| Engineering to set up | High | Low | None | None | None (PM-owned) |

---

## What Glean Is Good At (And We Don't Compete With)

Glean excels at **enterprise search** — finding a specific Confluence page, a Slack message from 3 months ago, or a Google Doc across the company. It is a retrieval tool.

We are not building a search tool. We are building an **action layer** — a system that takes context and produces Phenom-specific, validated, actionable outputs.

**The right analogy:**
- Glean = Google Search for your company
- Phenom Brain = Senior PM Assistant who knows your product deeply

They can coexist. Glean finds the raw information. The Brain synthesizes it into action.

---

## Andrej Karpathy's LLM Wiki — The Inspiration

In 2024, Andrej Karpathy (co-founder of OpenAI, former Tesla AI lead) proposed the concept of an "LLM Wiki" — a curated, version-controlled knowledge base maintained by a team that:
- Grounds LLMs in organization-specific context
- Reduces hallucination by replacing generic training data with specific knowledge
- Is updated by humans who know the domain
- Costs far less than fine-tuning a model

**The Phenom Brain IS an LLM Wiki.** Our markdown files are the wiki. Our update pipeline keeps it current. Our skills are the "how to use the wiki" layer.

This is not a novel idea we invented — it is an industry-validated pattern that top engineering and product teams are implementing. We are bringing it to Phenom's PM workflow.

---

## Three Approaches We Considered

| Approach | Description | Pros | Cons | Verdict |
|----------|-------------|------|------|---------|
| **Approach 1: Claude.ai Projects** | Upload Brain files to Claude Project Knowledge | Zero setup, instant, shareable | No Jira push, no live data, manual copy-paste | Start here for quick wins |
| **Approach 2: Cursor Brain** ← **We are here** | Local Brain files + Cursor + MCP connectors | Full automation, Jira push, live data, all tools | 2-day setup, some Cursor familiarity needed | Best for POC and scale |
| **Approach 3: Full RAG + Vector DB** | Embed all files in vector DB, semantic search retrieval | Handles 100+ files, cross-module search | Engineering needed, 1–2 weeks | Phase 2, when 5+ modules |

**Recommendation:** Approach 1 for today. Approach 2 as our target (current POC). Approach 3 on the roadmap.

---

## Tim's Phenom Product Copilot — How We Differ

A colleague (Tim) built a similar system called "Phenom Product Copilot." Here is how the Phenom Brain compares:

| Dimension | Tim's Copilot | Phenom Brain |
|-----------|--------------|--------------|
| Scope | Specific to Hiring Intelligence + Automation Engine | Generic framework — any module can adopt it |
| Structure | Single flat context file | Hierarchical: Foundation + Module + Skills + Memory |
| Token optimization | Not addressed | Smart routing + prompt caching (77% cheaper) |
| Auto-update | Manual | Event-triggered + weekly scheduled |
| Active learning | No | Yes — lessons.md captures PM corrections |
| Spec-driven dev | No | Yes — spec_skill.md for AIDLC |
| Cross-tool | Cursor-specific | Tool-agnostic (Cursor, Claude, Kiro, API) |
| Guardrails | Basic | Full guardrails + persona behavior |
| Validators | No | INVEST + Phenom-specific quality gates |

**Bottom line:** Tim's work proved the concept. The Phenom Brain is the productized, scalable version — built for any PM, any module, with enterprise-grade cost control and quality gates.
