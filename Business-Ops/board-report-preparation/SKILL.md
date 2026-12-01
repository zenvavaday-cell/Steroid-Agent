---
name: board-report-preparation
description: Assembles board packs with metrics, variance commentary, risks, and decisions requested. Use for board meetings and investor updates.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: business-ops
---

# Board Report Preparation

## Overview

A board pack is a decision instrument, not a data dump. Directors have limited time and need to see performance against plan, the few issues that matter, and the decisions they are being asked to make. The pack should be consistent with prior periods, honest about misses, and short enough to read before the meeting.

The discipline is a fixed metric set, variance analysis with causes, a risk register, and explicit asks. Everything else is appendix.

## When to use

- Preparing a quarterly board meeting.
- Writing a monthly investor update.
- Assembling a board committee pre-read.
- Preparing for an annual budget approval.
- Communicating a major event to the board.
- Onboarding a new director.

Do not send a raw financial export or a 90-slide deck. Curate.

## Workflow

### 1. Confirm the agenda and decisions

Ask the chair what decisions are needed and who owns each item. Build the pack around those decisions.

| Item | Owner | Decision requested | Time |
| --- | --- | --- | --- |
| Q3 performance | CEO | None, informational | 15 min |
| 2027 budget | CFO | Approve | 30 min |
| Hiring plan | CEO | Approve | 20 min |
| Fundraise timing | CEO | Direction | 20 min |

### 2. Use a stable metric set

Keep definitions and periods consistent. Restating a metric without explanation destroys trust.

| Category | Metrics |
| --- | --- |
| Growth | ARR, net new ARR, growth rate, pipeline |
| Retention | Gross and net revenue retention, logo churn |
| Unit economics | CAC, payback, LTV/CAC, gross margin |
| Cash | Burn, runway, cash balance, forecast |
| Execution | Hiring plan, product milestones, OKRs |

### 3. Build the variance analysis

Compare actual to plan and to prior period. Explain material variances by driver, not by account.

```text
ARR: $12.4M actual vs $13.1M plan (-5.3%)
  - new business: -$0.4M (two slipped enterprise deals)
  - expansion: -$0.2M (lower seat growth in mid-market)
  - churn: -$0.1M (one logo, offset by downsell)
```

### 4. Write the CEO narrative

Two pages at most: what happened, why, what changes, and what is needed. Lead with the most important issue, even if it is bad news.

### 5. Summarize the financials

Include the income statement, cash flow, balance sheet summary, and a 13-week or 12-month cash forecast. Show the assumptions behind the forecast.

### 6. Present the risk register

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| Enterprise pipeline concentration | Medium | High | Diversify ICP | CRO |
| Key hire gap | High | Medium | Contractor + search | CEO |
| Cloud cost growth | High | Medium | Commitment plan | CTO |

### 7. State the asks

Every decision item needs options, a recommendation, and the consequences of no decision. Directors should not have to infer what is wanted.

```text
Decision: approve 2027 hiring plan of 24 roles
Options: (a) 24 roles, (b) 18 roles, (c) freeze
Recommendation: (b) 18 roles, preserves runway through Q4 2027
No decision: hiring stops, product roadmap slips one quarter
```

### 8. Review, rehearse, and distribute

Have the CFO and CEO review for consistency. Rehearse the narrative. Send the pack at least three business days before the meeting, with a one-page summary in the body.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Agenda | Decisions and owners confirmed |
| Consistency | Metrics match prior definitions and periods |
| Variance | Material differences explained by driver |
| Narrative | Two pages, leads with the key issue |
| Financials | Statements tie and forecast assumptions stated |
| Risks | Register includes likelihood, impact, owner |
| Asks | Options, recommendation, and consequence |
| Timing | Pack distributed at least three days ahead |

## Gotchas

- A pack that hides bad news destroys credibility. Lead with it.
- Changing metric definitions between periods looks like manipulation even when it is not.
- Variance explanations by account number are not explanations. Use drivers.
- Too many slides means no one reads the pre-read.
- A forecast without assumptions cannot be challenged or trusted.
- Board members may not share the operating context. Define acronyms.
- A risk register without owners is theater.
- Asking for approval without options forces a yes or no.
- Financial statements that do not tie invite questions and erode confidence.
- Distributing late turns the meeting into a reading session.
- Board minutes should record decisions, not discussion. Prepare the draft.
- A board pack is confidential. Control distribution and watermark where needed.

## Output contract

```json
{
  "meeting": "Board of Directors, Q4 2026",
  "date": "2026-12-15",
  "agenda": [
    {"item": "Q3 performance", "owner": "CEO", "decision": null},
    {"item": "2027 budget", "owner": "CFO", "decision": "approve"}
  ],
  "metrics": {
    "arr": {"actual": 12400000, "plan": 13100000, "variance_pct": -0.053},
    "nrr": {"actual": 1.08, "prior": 1.12},
    "burn": {"actual": 850000, "plan": 900000},
    "runway_months": 19
  },
  "variance_drivers": ["two enterprise deals slipped", "mid-market seat growth slowed"],
  "risks": [{"risk": "pipeline concentration", "likelihood": "medium", "impact": "high", "owner": "CRO"}],
  "decisions": [
    {"ask": "approve 2027 hiring plan", "options": ["24", "18", "freeze"], "recommendation": "18", "consequence_of_no": "roadmap slips"}
  ],
  "distribution": {"sent": "2026-12-10", "classification": "confidential"}
}
```

## Checklist

- [ ] Agenda and decisions confirmed with the chair.
- [ ] Metric definitions stable and documented.
- [ ] Actual vs plan vs prior period computed.
- [ ] Material variances explained by driver.
- [ ] CEO narrative written and concise.
- [ ] Financial statements tie.
- [ ] Forecast assumptions stated.
- [ ] Risk register current with owners.
- [ ] Decisions include options and recommendation.
- [ ] Pack reviewed and distributed on time.

## Related skills

- `budget-variance-analysis` for the variance decomposition.
- `kpi-dashboard-design` for metric definitions.
- `three-statement-model-reconciliation` for financial statement integrity.
- `working-capital-forecasting` for cash and runway.
