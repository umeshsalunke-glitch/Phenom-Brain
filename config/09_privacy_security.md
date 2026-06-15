# Privacy & Security — Data Protection Rules

## Storage
- All Brain files stored in **private Git repository** (company-managed, not public)
- Role-based access: Foundation = PM Lead + above. Module Brain = module PM only
- Specs folder = readable by dev team for that module only
- No Brain files stored on third-party AI platforms (Claude.ai, ChatGPT) permanently

## PII Rules
- **No customer names** stored in any Brain file — use "Customer A", "TA Leader at Enterprise Co."
- **No customer email addresses** in any file
- **No pricing information** in shared foundation files
- **No unreleased roadmap details** in files accessible to non-PM roles
- Meeting notes may contain names — remove before committing to Brain

## AI Data Policy
- **Cursor + Claude (Enterprise/Team tier):** Anthropic does not train on your data
- **Claude.ai Projects (Business tier):** Data not used for training
- **Verify** your organization's Anthropic/Cursor tier before uploading sensitive files
- For highly sensitive content (M&A, pricing, HR): do NOT put in Brain files — keep in separate secure vault

## Audit Trail
- Every Brain file change is a Git commit: who changed it, when, what changed
- Git history = full audit log, meets SOC2 change management requirements
- Monthly review of access logs recommended

## Guardrail Reinforcement
- AI cannot access files outside the `phenom-brain/` folder unless explicitly granted
- AI cannot write to any external system (Jira, Confluence, Slack) without PM executing the command
- See `config/02_guardrails.md` for full list of restricted actions
