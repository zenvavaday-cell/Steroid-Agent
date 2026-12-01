---
name: usability-test-analysis
description: Plans tasks and analyzes recordings, metrics, and quotes into prioritized usability findings. Use for moderated and unmoderated studies.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: product-design
---

# Usability Test Analysis

## Overview

A usability test produces evidence about where people struggle, why, and how severe the problem is. The analysis turns recordings and metrics into findings that a team can act on. A highlight reel of funny moments is not analysis. Neither is a task-success table without the observed cause.

The output is a prioritized list of findings with evidence, severity, affected users, and recommended fixes.

## When to use

- Before launching a new flow or feature.
- After a redesign to verify improvement.
- When support tickets or analytics suggest a usability problem.
- Comparing two design directions.
- Establishing a baseline for a product area.
- Testing accessibility with assistive technology users.

Do not use a five-person test to estimate population prevalence. Use it to find problems, then validate with analytics.

## Workflow

### 1. Write the research questions

State what the team needs to learn and the decisions the study will inform. Avoid questions that only confirm the design.

```text
question: can new users complete checkout without support?
decision: ship, iterate, or redesign the payment step
```

### 2. Define tasks and success criteria

Each task needs a scenario, a start state, a success condition, and a time limit. Do not lead the participant.

| Task | Scenario | Success | Limit |
| --- | --- | --- | --- |
| T1 | Buy one item with a saved card | Order confirmed | 5 min |
| T2 | Apply a discount code | Discount applied | 3 min |
| T3 | Change shipping address | Address saved | 3 min |

### 3. Recruit representative participants

Match the target users on relevant experience, device, and accessibility needs. Screen out employees and experts. Five to eight participants per segment is typical for qualitative discovery.

### 4. Moderate consistently

Use a script, think-aloud, and neutral probes. Do not rescue the participant. Record task start and end, errors, assists, and verbatim quotes.

```text
moderator: "What are you thinking right now?"
(not) "Try the button on the right."
```

### 5. Capture metrics

| Metric | Definition |
| --- | --- |
| Task success | Completed without assistance |
| Time on task | Start to success or timeout |
| Error count | Wrong actions or recoverable mistakes |
| Assist count | Moderator intervention |
| Satisfaction | Post-task SEQ (1-7) |
| Ease | Single ease question |

### 6. Code the observations

Tag each friction point with a location, a cause, and a severity. Use a shared codebook so two analysts categorize consistently.

| Finding | Location | Cause | Severity | Participants |
| --- | --- | --- | --- | --- |
| Discount field hidden | Checkout | Discoverability | High | 5/8 |
| Address form resets | Shipping | State handling | Critical | 6/8 |
| Card error unclear | Payment | Error message | Medium | 3/8 |

### 7. Prioritize by severity and frequency

Severity considers impact on task completion, frequency, and persistence. A blocker seen by two participants can outrank a minor annoyance seen by all.

```python
def priority(severity, frequency, persistence):
    weights = {"critical": 4, "high": 3, "medium": 2, "low": 1}
    return weights[severity] * frequency * persistence
```

### 8. Recommend and validate

For each finding, recommend a fix and a way to verify it. Tie findings to analytics where possible. Share clips with consent and remove PII. Re-test after changes.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Questions | Research questions and decisions stated |
| Tasks | Scenario, success, and limit defined |
| Participants | Representative and screened |
| Moderation | Consistent script and neutral probes |
| Metrics | Success, time, errors, and satisfaction captured |
| Coding | Codebook applied consistently |
| Prioritization | Severity and frequency documented |
| Evidence | Quotes and clips with consent |
| Follow-up | Fixes and verification assigned |

## Gotchas

- Leading tasks produce false success. Describe the goal, not the UI path.
- Rescuing a stuck participant hides a real usability problem.
- Small samples find problems, not prevalence. Do not report "80% of users."
- Think-aloud changes behavior. Triangulate with metrics and analytics.
- A beautiful prototype can mask missing states and errors. Test edge cases.
- Recruiting friends or colleagues produces expert blind spots.
- Satisfaction scores from five people are directional at best.
- One loud participant can dominate the findings. Count and compare.
- Severity without frequency overweights rare catastrophic issues, and vice versa.
- Recording without consent is unethical and often illegal.
- Accessibility testing needs participants who use assistive technology.
- A finding without a recommended fix leaves the team stuck.

## Output contract

```json
{
  "study": "checkout usability, round 2",
  "questions": ["can new users complete checkout without support?"],
  "participants": {"count": 8, "segments": ["new", "returning"], "devices": ["mobile", "desktop"]},
  "tasks": [{"id": "T1", "success_rate": 0.75, "median_seconds": 142, "errors": 11}],
  "findings": [
    {
      "id": "F-02",
      "title": "Address form resets after validation error",
      "location": "shipping step",
      "severity": "critical",
      "frequency": "6/8",
      "cause": "form state not preserved",
      "evidence": ["clip-06", "quote-12"],
      "recommendation": "preserve field values and focus the first error",
      "owner": "checkout"
    }
  ],
  "priority_order": ["F-02", "F-01", "F-03"],
  "next_step": "fix F-02 and re-test with 5 participants"
}
```

## Checklist

- [ ] Research questions and decisions defined.
- [ ] Tasks have scenarios, success criteria, and limits.
- [ ] Participants representative and screened.
- [ ] Script and neutral probes prepared.
- [ ] Metrics captured consistently.
- [ ] Observations coded with a shared codebook.
- [ ] Findings prioritized by severity and frequency.
- [ ] Evidence collected with consent and redacted.
- [ ] Fixes recommended with owners.
- [ ] Re-test planned.

## Related skills

- `ux-heuristic-evaluation` for expert review before testing.
- `user-research-synthesis` for combining studies into themes.
- `design-critique-facilitation` for acting on findings.
- `product-metrics-instrumentation` for validating at scale.
