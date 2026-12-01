---
name: okr-alignment-review
description: Reviews objectives and key results for outcome orientation, measurability, and cross-team alignment. Use for quarterly planning.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: business-ops
---

# OKR Alignment Review

## Overview

OKRs work when objectives name a meaningful change and key results measure whether it happened. They fail when they become a task list, a dashboard of activity metrics, or a set of goals that no team can influence.

The review checks outcome orientation, measurability, ambition, ownership, and alignment across teams. It also checks the dependency map: whose OKRs must move together, and where there is a conflict.

## When to use

- Quarterly OKR planning and finalization.
- Mid-quarter check-ins.
- Reviewing OKRs after a strategy or reorganization change.
- Coaching a team whose OKRs are activity-based.
- Aligning objectives across product, engineering, sales, and operations.
- Preparing an annual goal-setting cycle.

Do not use OKRs as a performance-review scorecard. That encourages sandbagging and discourages ambition.

## Workflow

### 1. Start from the strategy

Each objective should trace to a company priority. If a team cannot explain which priority its objective serves, cut it.

```text
company priority: improve retention for mid-market accounts
team objective: make mid-market customers successful within 90 days
```

### 2. Write outcome objectives

An objective is qualitative and aspirational but concrete. It should describe a changed state, not an activity.

| Weak | Stronger |
| --- | --- |
| Launch the new onboarding flow | New mid-market customers reach first value in under 7 days |
| Improve support | Support resolves issues in one touch for 80% of tickets |
| Grow revenue | Expand revenue per mid-market account by 15% |

### 3. Write measurable key results

Each key result needs a baseline, a target, a source, and a date. Three to five per objective.

```text
KR1: median time-to-first-value from 14 days to 7 days (product analytics, 2027-03-31)
KR2: 90-day retention from 72% to 80% (warehouse cohort, 2027-03-31)
KR3: onboarding completion from 61% to 75% (event tracking, 2027-03-31)
```

Avoid binary milestones unless they are genuinely transformative. "Ship feature X" is a task, not a result.

### 4. Check influence and ownership

A team must be able to move its key results. If a KR depends mostly on another team, make the dependency explicit or move the KR.

| KR | Owner | Primary influence | Dependency |
| --- | --- | --- | --- |
| Time-to-first-value | Product | Onboarding flow | Support staffing |
| 90-day retention | Success | Customer program | Product reliability |

### 5. Map cross-team dependencies

List pairs of OKRs that must move together and pairs that conflict. Resolve conflicts before the quarter starts.

```text
product: reduce time-to-first-value
support: reduce cost per ticket
conflict: faster onboarding may require more white-glove support
resolution: automate the top 5 onboarding steps before reducing staffing
```

### 6. Set ambition and confidence

Use a target that is achievable with stretch, not a sandbagged number. Record the confidence at the start and update it at check-ins.

| Level | Meaning |
| --- | --- |
| Committed | Expected to hit with high confidence |
| Aspirational | 50-70% confidence, requires a change |
| Learning | Hypothesis to validate, not a delivery target |

### 7. Run the review

Score each objective on clarity, outcome orientation, measurability, ownership, and alignment. Flag issues and rewrite before publishing.

```python
def review_score(okr):
    checks = {
        "outcome": okr["objective_type"] == "outcome",
        "measurable": all(kr.get("baseline") is not None and kr.get("target") is not None for kr in okr["krs"]),
        "owned": bool(okr.get("owner")),
        "aligned": bool(okr.get("priority")),
        "dated": all(kr.get("due") for kr in okr["krs"]),
    }
    return sum(checks.values()) / len(checks), checks
```

### 8. Publish and check in

Publish a single source of truth. Check in every two weeks on confidence and blockers, not only on the number. At quarter end, score attainment and write what was learned.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Strategy link | Every objective traces to a priority |
| Outcome | Objectives describe a changed state |
| Measurable | KRs have baseline, target, source, date |
| Influence | Owner can move the KR |
| Alignment | Dependencies and conflicts mapped |
| Ambition | Confidence level recorded |
| Count | Three to five KRs per objective |
| Cadence | Biweekly check-ins scheduled |

## Gotchas

- OKRs that list projects become a task tracker. Measure the result.
- A KR without a baseline cannot show progress.
- Too many OKRs dilute focus. Fewer, bigger goals win.
- Sandbagged targets make the team look good and the company slow.
- Tying OKRs directly to compensation encourages gaming.
- A KR owned by a team that cannot influence it is a dependency, not a goal.
- Cross-team conflicts discovered mid-quarter are expensive. Map them early.
- A binary launch milestone can hide whether the launch worked.
- Changing OKRs every month destroys focus. Change them when the strategy changes.
- Scoring 100% every quarter may mean the targets are too easy.
- OKRs are not a substitute for a roadmap or a performance review.
- A team with no OKR may be doing necessary operations. Do not force one.

## Output contract

```json
{
  "quarter": "2027-Q1",
  "company_priority": "mid-market retention",
  "objectives": [
    {
      "objective": "New mid-market customers reach first value in under 7 days",
      "owner": "product",
      "type": "outcome",
      "confidence": 0.6,
      "krs": [
        {"kr": "median time-to-first-value", "baseline": 14, "target": 7, "unit": "days", "source": "product analytics", "due": "2027-03-31"},
        {"kr": "90-day retention", "baseline": 0.72, "target": 0.80, "unit": "ratio", "source": "warehouse cohort", "due": "2027-03-31"}
      ]
    }
  ],
  "dependencies": [
    {"teams": ["product", "support"], "type": "conflict", "resolution": "automate top onboarding steps before reducing staffing"}
  ],
  "review": {"score": 0.9, "issues": ["KR2 source needs a defined cohort"]},
  "cadence": {"check_in": "biweekly", "scoring": "2027-04-05"}
}
```

## Checklist

- [ ] Objectives trace to company priorities.
- [ ] Objectives describe outcomes, not activities.
- [ ] Every KR has baseline, target, source, and date.
- [ ] Three to five KRs per objective.
- [ ] Owner can influence each KR.
- [ ] Cross-team dependencies and conflicts mapped.
- [ ] Confidence recorded at the start.
- [ ] Review score applied and issues fixed.
- [ ] OKRs published in one place.
- [ ] Biweekly check-ins and end-of-quarter scoring scheduled.

## Related skills

- `kpi-dashboard-design` for metric definitions and reporting.
- `product-requirements-document` for linking goals to delivery.
- `budget-variance-analysis` for financial goal tracking.
- `meeting-notes-action-items` for check-in follow-ups.
