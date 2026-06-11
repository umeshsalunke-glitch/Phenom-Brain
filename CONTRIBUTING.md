# How to Add Your Module to the Phenom Brain

## Who is this for?
Any PM at Phenom who wants to set up the Brain for their product module.

## What you need
- Access to this repo (ask Umesh for invite)
- Cursor IDE installed
- Your Atlassian (Jira + Confluence) credentials

## Time required
~2 hours to set up your module brain from scratch.

---

## Step 1: Clone the repo (5 min)

```bash
git clone https://github.com/[phenom-org]/phenom-brain.git
cd phenom-brain
```

Open the folder in Cursor.

---

## Step 2: Create your module folder (2 min)

Copy the Form Builder module as a template:

```bash
cp -r modules/form-builder modules/[your-module-name]
```

Replace `[your-module-name]` with your product (e.g. `crm`, `chatbot`, `hrm`, `workflow`).

---

## Step 3: Update the config files (30 min)

Open each file in `modules/[your-module]/` and update with your product's details:

| File | What to update |
|------|---------------|
| `00_overview.md` | What your module is, its purpose, key capabilities |
| `01_personas.md` | Who uses your module specifically |
| `02_integrations.md` | What external systems your module connects to |
| `03_constraints.md` | Technical limits and known boundaries |
| `04_analytics.md` | Key metrics, success definitions, analytics events |
| `05_exemplar_stories.md` | 3–5 real high-quality past stories from your module |

**Tip:** Ask AI to help you fill these. In Cursor, type:
```
Help me fill in modules/[your-module]/00_overview.md for the [Product Name] module at Phenom.
Here's what I know about it: [describe your product in a few sentences]
```

---

## Step 4: Run the auto-builder (30 min)

The auto-builder pulls real data from Confluence and Jira to populate your Brain files.

```bash
# Set up credentials
cp .env.example .env
# Edit .env with your Atlassian email + API token

# Install dependencies
pip3 install requests python-dotenv

# Add your module to scripts/build_brain_from_confluence.py
# Find MODULE_CONFIG and add your module (see example in the file)

# Run the builder
python3 scripts/build_brain_from_confluence.py --module [your-module-name]
```

Review the `*_auto.md` files generated. If they look good, rename them:
```bash
mv modules/[your-module]/00_overview_auto.md modules/[your-module]/00_overview.md
```

---

## Step 5: Add your module inputs (20 min)

Create your inputs folder and add key files:

```bash
mkdir -p modules/[your-module]/inputs/roadmap
mkdir -p modules/[your-module]/inputs/customer
```

Add these files (plain text or copy-paste from your planning docs):
- `inputs/roadmap/current_quarter.md` — your Q2/Q3 priorities
- `inputs/customer/active_commits.md` — committed features with deadlines

---

## Step 6: Commit and push (5 min)

```bash
git add modules/[your-module]/
git commit -m "Add [Your Module] Brain — initial setup"
git push origin main
```

Done! Your module Brain is now live and accessible to you from any machine.

---

## Step 7: Test it (10 min)

In Cursor, try this prompt:

```
@modules/[your-module]/00_overview.md
@modules/[your-module]/01_personas.md
@foundation/04_story_format.md
@skills/story_skill.md

Write one user story for [a feature you're planning] in [Your Module].
Brief format. INVEST validated.
```

---

## How updates work

| What changes | How Brain stays fresh |
|-------------|----------------------|
| New Confluence doc | Run `build_brain_from_confluence.py` weekly |
| New Jira epics | Script auto-pulls on weekly run |
| Meeting notes | Drop `.md` file in `inputs/meeting-notes/` |
| Key decision | Add entry to `memory/decisions.md` |
| AI correction | Add entry to `memory/lessons.md` |

---

## Questions?

Slack: @umesh | Jira: PHEM project | This repo: raise a PR with your changes.
