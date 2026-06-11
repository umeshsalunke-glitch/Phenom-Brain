# Product Decisions — Architecture Decision Records (ADRs)

## Purpose
Key product decisions and the reasoning behind them.
AI reads this to understand WHY things are built a certain way — preventing suggestions that contradict past decisions.

## Format
```
## DECISION-[number]: [Short title]
**Date:** YYYY-MM-DD
**Status:** Active / Superseded / Deprecated
**Context:** What situation led to this decision
**Decision:** What was decided
**Reasoning:** Why this choice over alternatives
**Impact:** What modules/features this affects
**Do not suggest:** What AI should avoid recommending because of this decision
```

---

## Decision Log

*(Populate as key decisions are made)*

---

## Example Entry (Template)

## DECISION-001: Form Builder Uses Event-Driven Architecture
**Date:** 2026-Q1
**Status:** Active
**Context:** Form Builder needed to support real-time conditional logic without page refresh
**Decision:** Adopted event-driven architecture with client-side state management
**Reasoning:** Server-side rendering caused latency issues on complex forms with 20+ fields. Event-driven approach gives instant field show/hide with no round-trip.
**Impact:** All Form Builder stories involving field behavior must assume event-driven
**Do not suggest:** Server-side form validation for real-time conditional logic — already decided against

---

## DECISION-002: No Direct Database Access from Form Builder
**Date:** 2026-Q1
**Status:** Active
**Context:** Security and data isolation requirements
**Decision:** Form Builder calls HCM APIs — never direct DB queries
**Reasoning:** SOC2 compliance, multi-tenant isolation, API versioning control
**Impact:** All Form Builder stories involving data persistence must go through HCM API layer
**Do not suggest:** Direct SQL queries or DB access in Form Builder stories
