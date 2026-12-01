---
name: customer-journey-mapping
description: Maps customer journeys across stages, channels, pain points, and moments of truth with evidence. Use for experience strategy and service design.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: product-design
---

# Customer Journey Mapping

## Overview

A journey map shows what a customer is trying to do, what they experience, and where the organization helps or fails them. It is a research artifact, not a brainstorming poster. Every stage, action, and pain point should trace to evidence from interviews, analytics, or support data.

The map is useful when it changes a decision: which moment to fix, which team owns it, and how success will be measured.

## When to use

- Designing or redesigning an end-to-end experience.
- Aligning product, marketing, sales, and support around one customer view.
- Prioritizing fixes at the highest-friction moments.
- Onboarding a new team to a customer segment.
- Investigating a drop-off between channels or stages.
- Preparing a service blueprint for operations.

Do not build a map from internal assumptions alone. Validate with customers.

## Workflow

### 1. Define the segment and the scope

Name the persona, the goal, the start and end points, and the channels. A map for "all customers" is too broad to act on.

```text
persona: first-time buyer, mobile, 25-40
goal: purchase a gift without support
scope: discovery to delivery
channels: search, social, site, email, support
```

### 2. Gather evidence

Combine interviews, session recordings, analytics funnels, support tickets, and sales notes. Tag each data point with its source.

| Source | What it shows | Sample |
| --- | --- | --- |
| Interviews | Goals, emotions, workarounds | 12 customers |
| Analytics | Drop-off, time, paths | 90 days |
| Support tickets | Failure modes, language | 400 tickets |
| Sales notes | Objections, expectations | 20 deals |

### 3. Define the stages

Use the customer's stages, not the company's org chart. A common e-commerce map: trigger, discover, evaluate, purchase, receive, use, support, renew.

### 4. Capture actions, thoughts, and emotions

For each stage, record what the customer does, what they are trying to achieve, what they say, and how they feel. Use verbatim quotes where possible.

| Stage | Action | Thought | Emotion | Evidence |
| --- | --- | --- | --- | --- |
| Evaluate | Compare sizes | "Will it fit?" | Anxious | 7 interviews, size-guide tickets |
| Purchase | Enter payment | "Is this secure?" | Cautious | Funnel drop 18% |

### 5. Identify pain points and moments of truth

A moment of truth is where the customer forms a lasting judgment: first value, first failure, payment, delivery, renewal. Mark the pain points with frequency and severity.

```python
def pain_priority(pain):
    severity = {"blocker": 4, "major": 3, "minor": 2, "delight": 1}[pain["severity"]]
    return severity * pain["frequency"]
```

### 6. Map channels and backstage

Show which systems and teams support each stage. A customer-facing failure is often a backstage handoff problem.

| Stage | Frontstage | Backstage | Systems |
| --- | --- | --- | --- |
| Purchase | Checkout UI | Fraud review | Payments, risk |
| Delivery | Tracking page | Carrier integration | OMS, carrier API |

### 7. Prioritize opportunities

For each opportunity, state the customer problem, the proposed change, the expected outcome, the owner, and the evidence. Rank by impact and feasibility.

### 8. Validate and maintain

Walk the map with customers and frontline staff. Update it when the product or channel changes. A map older than two quarters is usually fiction.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Segment | Persona, goal, and scope defined |
| Evidence | Every stage has a source |
| Stages | Customer language, not org structure |
| Emotions | Supported by quotes or observations |
| Pain points | Frequency and severity recorded |
| Backstage | Systems and owners mapped |
| Opportunities | Owner, outcome, and evidence per item |
| Freshness | Review date set |

## Gotchas

- A map built in a workshop without customers is a hypothesis, not research.
- Too many personas make the map unusable. Pick the decision-relevant one.
- Company stages (marketing, sales, success) do not match the customer's mental model.
- Emotions without evidence become stereotypes.
- A map that ends at purchase misses retention and support, where loyalty is won or lost.
- Pain points without frequency lead to fixing the loudest complaint.
- Backstage gaps are often the root cause of frontstage friction.
- A beautiful map with no owner and no metric changes nothing.
- Journey maps age quickly after a redesign or channel change.
- Mapping every edge case produces a diagram nobody reads. Focus on the main path and key exceptions.

## Output contract

```json
{
  "persona": "first-time mobile buyer",
  "goal": "purchase a gift without support",
  "scope": "discovery to delivery",
  "evidence": {"interviews": 12, "sessions": 5000, "tickets": 400},
  "stages": [
    {
      "name": "evaluate",
      "actions": ["compare sizes", "read reviews"],
      "thoughts": ["will it fit?"],
      "emotion": "anxious",
      "pain_points": [{"issue": "size guide hard to find", "frequency": 0.42, "severity": "major"}],
      "channels": ["site", "search"],
      "backstage": ["catalog", "inventory"]
    }
  ],
  "moments_of_truth": ["first product view", "payment", "delivery"],
  "opportunities": [
    {"problem": "size uncertainty", "change": "inline fit assistant", "owner": "pdp", "metric": "return rate", "evidence": "7 interviews"}
  ],
  "review_date": "2027-03-01"
}
```

## Checklist

- [ ] Persona and scope defined.
- [ ] Evidence collected from multiple sources.
- [ ] Stages use customer language.
- [ ] Actions, thoughts, and emotions captured.
- [ ] Pain points have frequency and severity.
- [ ] Moments of truth identified.
- [ ] Backstage systems and owners mapped.
- [ ] Opportunities prioritized with metrics.
- [ ] Map validated with customers and staff.
- [ ] Review date set.

## Related skills

- `user-research-synthesis` for interview and survey themes.
- `ux-heuristic-evaluation` for interface-level problems.
- `sop-generation` for service blueprints and operational handoffs.
- `kpi-dashboard-design` for journey metrics.
