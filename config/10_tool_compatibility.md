# Tool Compatibility — Brain Is Tool-Agnostic

## Core Principle
The Brain is just markdown files in a folder structure.
It works with ANY AI tool that can read files and call an LLM.
We are NOT locked into Cursor or Claude.

---

## Supported Tools

### Cursor (Primary — Recommended)
- **How:** Add `phenom-brain/` folder to context via `@phenom-brain`
- **Best for:** Story generation, Jira push (MCP), live data connectors, code + spec generation
- **MCP connectors:** Jira, Confluence, Slack, Google Drive, Gmail
- **Skill:** Full automation — Brain reads context, runs skills, pushes to Jira

### Claude.ai Projects (Secondary)
- **How:** Upload foundation + relevant module files to Project Knowledge
- **Best for:** Quick story drafts, stakeholder replies, daily intelligence — without MCP
- **Limitation:** No Jira auto-push, no live data — output is manual copy-paste
- **Setup time:** 1 hour

### Kiro (AIDLC / Spec-Driven Dev)
- **How:** Point Kiro at `specs/` folder output
- **Best for:** AI-driven development — Kiro reads Brain-generated specs to write code
- **PM role:** Spec Author. Kiro = Builder.
- **Status:** Phase 2 (when team adopts spec-driven development)

### ChatGPT Custom GPT
- **How:** Upload Brain files as knowledge base, configure system prompt from skills/
- **Best for:** Sharing with non-Cursor PMs, lightweight team assistant
- **Limitation:** No MCP, no live data, limited file size

### Claude API / OpenAI API (Programmatic)
- **How:** Load Brain files programmatically in system prompt
- **Best for:** Scheduled automation — daily intelligence, weekly reports, auto-refresh agents
- **Status:** Phase 2 (when team builds automation pipelines)

---

## Migration Safety
If we switch tools (e.g., Cursor → Kiro as primary), the Brain files don't change.
Only the tool changes. Investment is in knowledge, not in the tool.

---

## Rule: Keep Brain Files Tool-Agnostic
- No Cursor-specific syntax inside Brain files
- No Claude-specific formatting inside skills
- Prompts in skills/ should work with GPT-4, Claude, Gemini equally
- Test: can you run the skill by pasting the content into any chat interface? If yes, it's tool-agnostic.
