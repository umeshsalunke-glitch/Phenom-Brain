# GitHub Setup — Phenom Brain Central Repo

## Step 1: Initialize local git (run once in Terminal)

```bash
cd /Users/umesh.salunke/pm-workspace/ai-in-pm-deck/story-creation-brain/phenom-product-brain
git init
git add .
git commit -m "Initial Phenom Brain — Form Builder module + Foundation layer"
```

## Step 2: Create GitHub repo

1. Go to https://github.com/new
2. Name: `phenom-brain`
3. Visibility: **Private** (change to Internal when ready for team)
4. Do NOT initialize with README (we already have one)
5. Click Create repository

## Step 3: Push to GitHub

```bash
git remote add origin https://github.com/[your-github-username]/phenom-brain.git
git branch -M main
git push -u origin main
```

## Step 4: Invite team members (GitHub Settings)

Settings → Collaborators → Add people:
- Add each PM by their GitHub username or email

---

## Auto-update setup (GitHub Actions)

Create this file to auto-run the Brain builder weekly:

**File:** `.github/workflows/weekly-brain-refresh.yml`

```yaml
name: Weekly Brain Refresh
on:
  schedule:
    - cron: '0 6 * * 1'  # Every Monday 6 AM UTC
  workflow_dispatch:       # Also allows manual trigger

jobs:
  refresh:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install requests python-dotenv
      - name: Refresh Form Builder Brain
        env:
          ATLASSIAN_EMAIL: ${{ secrets.ATLASSIAN_EMAIL }}
          ATLASSIAN_API_TOKEN: ${{ secrets.ATLASSIAN_API_TOKEN }}
          ATLASSIAN_DOMAIN: phenompeople.atlassian.net
        run: |
          python3 scripts/build_brain_from_confluence.py --module form-builder
          # Add more modules here as you onboard them:
          # python3 scripts/build_brain_from_confluence.py --module crm
      - name: Commit updated files
        run: |
          git config user.email "brain-bot@phenom.com"
          git config user.name "Phenom Brain Bot"
          git add -A
          git diff --staged --quiet || git commit -m "chore: weekly Brain refresh $(date +%Y-%m-%d)"
          git push
```

**Add GitHub Secrets** (repo Settings → Secrets → Actions):
- `ATLASSIAN_EMAIL` → your Phenom email
- `ATLASSIAN_API_TOKEN` → your Atlassian API token from https://id.atlassian.com/manage-profile/security/api-tokens

---

## How to use the central Brain in Cursor

Instead of referencing local files, other PMs:

1. Clone the repo: `git clone https://github.com/[org]/phenom-brain.git`
2. Reference it in Cursor: `@phenom-brain/modules/form-builder/00_overview.md`

OR use the Git pull before each session:
```bash
cd phenom-brain && git pull
```

---

## For other PMs to add their module

See: `CONTRIBUTING.md` in this repo.
