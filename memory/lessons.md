# Lessons Learned — Active Learning Log

## Purpose
Every time a PM corrects an AI output, that correction is captured here as a rule.
The Brain gets smarter with every use. Same mistake never happens twice.

## How to Add a Lesson
After correcting AI output, add an entry below:
```
**Date:** YYYY-MM-DD
**Context:** What task was running (e.g., story generation for Form Builder)
**AI did:** What the AI output incorrectly
**PM corrected:** What the right answer is
**Rule:** The general rule derived from this correction
```

---

## Lessons Log

---

**Date:** 2026-05-28
**Context:** Story and Epic generation for Form Builder (Email-First Apply Flow)
**AI did:** Used the abbreviation "JAF" throughout generated stories, descriptions, and Jira issues
**PM corrected:** Always write the full term "Job Application Form" — never shorten to "JAF" or any other abbreviation
**Rule:** Never use "JAF" in any output — always write "Job Application Form". This applies to all generated stories, Jira descriptions, narratives, acceptance criteria, and any written communication. The same principle applies to ALL terms — always use the full name. Never abbreviate product names, personas, modules, or domain concepts in output.

---

**Date:** 2026-05-28
**Context:** Jira issue creation for PHEM project (Epic + 2 Stories for Email-First Apply Flow)
**AI did:** Fetched two full issue-type metadata files (~350 KB each) to discover required custom fields, made multiple failed creation attempts due to missing fields, resulting in ~$1.60 cost for 3 issues
**PM corrected:** Use one existing issue lookup to extract all required field IDs and values, then create all issues in a single parallel batch
**Rule:** Jira creation workflow for PHEM (and any project) must follow this sequence — (1) search for one recent existing issue of the same type and extract all custom field IDs and allowed values from it, (2) identify all required fields in one pass, (3) create all issues in parallel in one batch, (4) if project templates override descriptions on create, run a single parallel edit batch after. Never fetch full metadata files. Target: 4 API calls total for Epic + 2 Stories.

---

**Date:** 2026-05-28
**Context:** Jira issue creation — descriptions appeared empty after creation
**AI did:** Passed description in the create call, but the PHEM project-level template silently overwrote it
**PM corrected:** After creation, always run a parallel editJiraIssue batch to set all descriptions explicitly
**Rule:** For PHEM project (and any Jira project with default description templates), always follow create with an immediate parallel edit batch to set descriptions. Do not rely on the create call alone to persist description content.

---

## Example Entries (Template)

**Date:** 2026-05-28
**Context:** Story generation for Form Builder conditional logic
**AI did:** Generated story with "user" as persona instead of "Recruiter"
**PM corrected:** Changed persona to "Recruiter (non-technical)"
**Rule:** For Form Builder stories, always use "Recruiter" or "TA Admin" as persona — never generic "user"

---

**Date:** 2026-05-28
**Context:** Story generation for mobile-responsive form fields
**AI did:** Included desktop-only solution without mobile consideration
**PM corrected:** Added mobile-first AC — "Displays correctly on iOS Safari and Android Chrome"
**Rule:** All Form Builder stories must include a mobile-responsive AC unless explicitly stated as desktop-only

---

## Monthly Review
At the end of each month, PM Lead reviews this file and:
1. Promotes recurring lessons into the relevant module Brain file as permanent rules
2. Removes one-off or superseded lessons
3. Shares top 3 lessons with other module PMs to improve their Brains
