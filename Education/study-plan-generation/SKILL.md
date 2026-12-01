---
name: study-plan-generation
description: Creates realistic study plans from deadlines, prerequisites, available time, and retrieval practice. Use for exam prep and self-directed learning.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: education
---

# Study Plan Generation

## Overview

A study plan is a schedule of retrieval practice, not a list of chapters to reread. It starts with a diagnostic, allocates time by gap and exam weight, spaces review across days, and includes buffer for life. The plan should be realistic enough to follow and flexible enough to survive a missed day.

Most plans fail because they assume perfect adherence. Build the recovery rule into the plan.

## When to use

- Preparing for an exam or certification.
- Planning a self-directed course or language goal.
- Scheduling remediation after a diagnostic.
- Coordinating a study group.
- Returning to study after a break.

Do not use for a one-hour review session. Use `adaptive-spaced-repetition-scheduling` for flashcard timing.

## Workflow

### 1. Clarify the goal and constraints

Record the target, deadline, exam format, available hours per week, fixed commitments, and preferred study times. Ask about sleep and energy, not just free time.

```text
goal: pass the AWS Solutions Architect Associate exam
date: 2027-02-15 (11 weeks)
available: 8 hours/week, weekday evenings and Sunday morning
format: 65 questions, 130 minutes, scenario-based
```

### 2. Run a diagnostic

Use a practice test or a prerequisite check to estimate current mastery by topic. Do not allocate equal time to strong and weak areas.

| Topic | Weight | Diagnostic | Gap |
| --- | --- | --- | --- |
| Networking | 20% | 55% | High |
| Storage | 15% | 80% | Low |
| Security | 25% | 60% | Medium |
| Migration | 20% | 45% | High |
| Cost | 20% | 75% | Low |

### 3. Build the topic graph

List prerequisites and dependencies. A weak prerequisite blocks later topics, so schedule it first.

```text
networking basics -> VPC -> subnets and routing -> security groups -> hybrid connectivity
```

### 4. Allocate time by gap and weight

Use a weighted score rather than equal hours.

```python
def allocate(topics, total_hours):
    weights = {
        t["name"]: (1 - t["score"]) * t["weight"]
        for t in topics
    }
    total = sum(weights.values())
    return {name: round(total_hours * w / total, 1) for name, w in weights.items()}
```

### 5. Schedule retrieval and spacing

Each topic gets an initial study block, a practice block, and at least two spaced reviews. Interleave related topics. End each week with a mixed quiz.

| Day | Focus | Activity | Minutes |
| --- | --- | --- | --- |
| Mon | Networking | Read + concept map | 60 |
| Tue | Networking | Practice questions | 45 |
| Wed | Security | Read + flashcards | 60 |
| Thu | Mixed | Retrieval quiz | 45 |
| Sun | Review | Weak-area retest | 90 |

### 6. Add checkpoints and adjustment rules

Set a weekly checkpoint: practice score, confidence, and time spent. If a topic is below target, move hours from a strong topic. If adherence is below 70%, reduce the plan before abandoning it.

```text
checkpoint: Sunday 18:00
if practice_score < 70%: add 60 minutes to the weakest topic next week
if adherence < 70%: cut the lowest-weight topic and protect sleep
```

### 7. Protect buffer and rest

Leave one unscheduled day per week and one buffer week before the deadline. Schedule sleep and breaks as fixed, not optional. A plan that ignores fatigue produces diminishing returns.

### 8. Validate realism

Compare total planned hours to available hours. Add 20% for overhead. If planned exceeds available, cut scope or extend the deadline.

```text
planned: 88 hours
available: 11 weeks * 8 = 88 hours
buffer at 20%: planned must be <= 70 hours
action: cut low-weight review or extend by 2 weeks
```

## Validation

| Gate | Pass criteria |
| --- | --- |
| Diagnostic | Baseline scores by topic |
| Allocation | Time weighted by gap and exam weight |
| Retrieval | Every topic has practice, not only rereading |
| Spacing | Each topic reviewed on at least two later days |
| Buffer | At least 15% of time unscheduled |
| Realism | Planned hours <= available hours with overhead |
| Checkpoints | Weekly review and adjustment rule defined |

## Gotchas

- Rereading and highlighting feel productive but produce weak retention. Use retrieval.
- The planning fallacy is reliable. Add 20% overhead and a buffer week.
- Equal time per chapter ignores exam weight and current gaps.
- A plan with no rest day collapses after one missed session.
- Cramming works for a test tomorrow, not for durable learning.
- Practice tests are diagnostic only if you review the errors, not just the score.
- A strong topic still needs spaced review; do not drop it entirely.
- Study groups can become social hours. Assign roles and a deliverable.
- Sleep deprivation cancels the benefit of extra study time.
- A plan that requires four hours on a workday is not realistic.
- If adherence is low, the plan is wrong before the learner is.
- The exam format matters. Practice under the same time limit and question style.

## Output contract

```json
{
  "goal": "AWS SAA-C03",
  "exam_date": "2027-02-15",
  "weeks": 11,
  "hours_available": 88,
  "hours_planned": 70,
  "diagnostic": {"networking": 0.55, "security": 0.6, "migration": 0.45},
  "allocation": {"networking": 18, "security": 16, "migration": 14, "storage": 8, "cost": 8, "mixed_review": 6},
  "weekly_checkpoint": {"day": "Sunday", "rule": "retest weakest topic; adjust next week"},
  "buffer": {"weekly_rest_day": "Saturday", "buffer_week": "2027-02-08"},
  "adherence_rule": "if <70%, cut lowest-weight topic before adding hours"
}
```

## Checklist

- [ ] Goal, deadline, and exam format defined.
- [ ] Available time and constraints recorded.
- [ ] Diagnostic completed by topic.
- [ ] Prerequisite graph built.
- [ ] Time allocated by gap and weight.
- [ ] Retrieval and spacing scheduled.
- [ ] Weekly checkpoints and adjustment rules set.
- [ ] Buffer and rest protected.
- [ ] Planned hours fit available hours.
- [ ] Plan reviewed after the first week.

## Related skills

- `adaptive-spaced-repetition-scheduling` for flashcard review timing.
- `prerequisite-knowledge-mapping` for dependency gaps.
- `longitudinal-mastery-tracking` for progress evidence.
- `formative-assessment-design` for weekly checks.
