# Failure Modes — What Breaks and How We Handle It

## Purpose
The Brain must be resilient. PMs need to trust this won't disrupt their workflow when something goes wrong.

---

## Failure Scenarios and Responses

| Failure | What Happens | How Brain Handles It |
|---------|-------------|---------------------|
| **Jira MCP goes down** | Can't pull live sprint data | Brain works offline with cached static files. Story generation still works — just without latest sprint context. PM is notified. |
| **Confluence MCP goes down** | Can't fetch latest docs | Use last-known version of module files. Flag files as "may be stale" in output. |
| **AI generates bad story that passes validator** | Story looks fine but is contextually wrong | PM is always the final gate. Nothing auto-pushes to Jira. Review step is mandatory. |
| **Brain file has outdated info** | AI gives answer based on old context | Every file has a `last_updated` date in header. Staleness threshold (e.g., 30 days) flagged in config/06_quality_checklist.md. |
| **PM saves a wrong correction to lessons.md** | Incorrect rule propagates to future outputs | PM can edit `memory/lessons.md` directly at any time. Lessons are reviewed monthly. |
| **Confluence page deleted** | Brain file becomes orphaned (points to dead source) | Weekly orphan check (runs every Monday) flags files with broken source links. PM removes or updates. |
| **Two PMs conflict on same Brain file** | Conflicting updates create inconsistency | Git PR process: each update is a commit. Conflicts resolved via PR review. Foundation files require PM Lead approval. |
| **Wrong module routed** | AI loads Form Builder context for a CRM request | PM can override: "Use CRM module context for this." Routing logic updated in config/00_routing.md. |
| **Token limit exceeded** | Very long conversation context hits model limit | Brain uses context compaction: summarizes prior turns, keeps Brain files fresh. Cursor handles this automatically. |
| **Demo environment breaks during VP meeting** | Live demo fails | Pre-generated sample output in `demo/sample_output.md` serves as fallback. Show the file directly. |

---

## Recovery Procedures

### If Brain gives clearly wrong output:
1. Do NOT push to Jira
2. Note what was wrong
3. Add correction to `memory/lessons.md`
4. Re-run the request — Brain now has the correction

### If a Brain file is clearly outdated:
1. Open the file
2. Update the `last_updated` date and content
3. Commit to Git with a note on what changed
4. The next AI call will use the updated version

### If MCP connectors are all down:
1. Brain still works for story generation (uses static files)
2. Skip the "push to Jira" step — do it manually
3. MCP reconnects automatically when service restores

---

## What Never Breaks
- Foundation files (local markdown — always available)
- Story generation (works offline)
- Validator logic (built into story_skill.md)
- Memory/lessons (local file — always readable)
