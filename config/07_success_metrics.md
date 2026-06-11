# Success Metrics — How We Know the Brain Is Working

## Why This Matters
Without metrics, the Brain is a science project. With metrics, it is a product with measurable ROI.

---

## Output Quality Metrics

| Metric | Definition | Target | How to Measure |
|--------|-----------|--------|----------------|
| Story acceptance rate | % of AI-generated stories accepted with no major PM edits | >80% | PM self-report at end of week |
| INVEST pass rate | % of stories passing all INVEST + Phenom criteria automatically | >90% | Validator log in skills/creation/story_skill.md |
| First-time accuracy | % of stories that go to Jira without any rework from dev team | >85% | Track "story clarification" Jira comments |
| Format compliance | % of stories matching Phenom story format exactly | >95% | Auto-check vs foundation/04_story_format.md |

---

## Speed Metrics

| Metric | Baseline (Without Brain) | Target (With Brain) |
|--------|-------------------------|---------------------|
| Time per story | 45–60 min | <10 min |
| Time per epic (3 stories) | 3–4 hrs | <20 min |
| Time to Jira push | Manual copy-paste, 15 min | <2 min (MCP auto-push) |
| PM hours saved per week | — | 8–12 hrs |

---

## Brain Health Metrics

| Metric | Definition | Target |
|--------|-----------|--------|
| Brain freshness score | % of files updated within their defined cadence | >95% |
| Lesson capture rate | # of PM corrections saved to memory/lessons.md per week | Minimum 2/week |
| Source link health | % of Brain files with valid, accessible source links | >90% |
| Module coverage | # of Phenom modules with a complete module brain | Grow by 1/month |

---

## Cost Metrics

| Metric | Target |
|--------|--------|
| Token cost per story | <$0.05 |
| Token cost per day per PM | <$0.50 |
| Monthly AI cost per PM | <$15 |
| Foundation cache hit rate | >80% of daily calls use cached foundation |

---

## Business Impact Metrics (Quarterly Review)

| Metric | How to Calculate |
|--------|-----------------|
| PM productivity gain | (hrs saved per week × weeks × hourly rate) |
| Story quality improvement | % reduction in dev clarification cycles |
| Delivery velocity | Story cycle time before vs after |
| Dev rework reduction | % drop in stories reopened for clarification |

---

## Reporting Cadence
- **Weekly:** PM self-reports acceptance rate + time saved (5-min Friday check-in)
- **Monthly:** PM Lead reviews all metrics, flags underperforming areas
- **Quarterly:** Brain improvement sprint — update files, refine skills, measure before/after
