---
name: incident-postmortem-generation
description: Produces blameless timelines, contributing factors, detection gaps, and owned action items from incident evidence. Use after outages and security or data incidents.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: engineering
---

# Incident Postmortem Generation

## Overview

A postmortem explains how a system failed, how the organization detected and responded, and what will change. It is not a trial. Blame suppresses the detail you need, and a single "root cause" usually hides the conditions that made the failure possible.

The output is a timeline with sources, an impact statement, contributing factors across technical and organizational layers, and action items with owners and due dates.

## When to use

- After a customer-impacting outage or degradation.
- After a security or data-integrity incident.
- After a near miss that could have been worse.
- When an incident reveals a detection or response gap.
- Before a reliability review or board update.

Do not use for a trivial alert with no impact. Note it in the operational log instead.

## Workflow

### 1. Gather evidence before writing

Collect alerts, dashboards, traces, logs, deploy history, feature-flag changes, chat transcripts, runbooks, tickets, and customer reports. Record the source and timestamp for each.

```bash
git log --since="2026-11-30 08:00" --until="2026-11-30 12:00" --oneline
kubectl rollout history deploy/api -n prod
```

### 2. Build a UTC timeline

| Time (UTC) | Event | Source |
| --- | --- | --- |
| 09:12 | Deploy starts | CI log |
| 09:14 | Error rate rises to 8% | Dashboard |
| 09:17 | Alert fires | PagerDuty |
| 09:21 | On-caller acknowledges | Incident channel |
| 09:29 | Rollback starts | CI log |
| 09:36 | Error rate returns to baseline | Dashboard |

Distinguish the trigger (the deploy) from the failure mechanism (a connection pool exhaustion) and the detection gap (the alert threshold was too high).

### 3. State the impact

Quantify users affected, requests failed, duration, SLO burn, revenue impact, data loss, and regulatory exposure. Use ranges when the data is uncertain and say so.

### 4. Identify contributing factors

Use a structured prompt:

- Trigger: what changed immediately before?
- Technical conditions: configuration, capacity, dependency, code path.
- Detection: why did it take this long to notice?
- Response: what slowed diagnosis or mitigation?
- Organizational: ownership, training, change review, on-call load.

Stop at factors you can act on. "Human error" is not a contributing factor; the missing guardrail is.

### 5. Separate what went well

Record what limited the impact: a canary, a rollback, a runbook, a failover, a clear alert. This is evidence for future investment, not praise.

### 6. Write action items that can be verified

Each action needs an owner, a due date, a priority, and a completion test.

| Action | Owner | Due | Verification |
| --- | --- | --- | --- |
| Add pool saturation alert | API team | 2026-12-08 | Alert fires in staging load test |
| Cap connection pool by instance | Platform | 2026-12-15 | Load test shows no queue growth |
| Add deploy canary gate | Release | 2026-12-20 | Canary aborts on 2% error rate |

### 7. Review and publish

Review with responders and affected teams. Remove speculation, protect customer data, and link the evidence. Publish within the policy window, usually 5 business days.

### 8. Track completion

Open tickets for every action. Review aging items weekly and report completion to the reliability owner. An action item without a ticket is a wish.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Timeline | Every major event has a UTC timestamp and source |
| Impact | Users, duration, SLO, and data impact quantified |
| Factors | Trigger, technical, detection, response, and organizational factors covered |
| Blameless | No individual blamed; system conditions named |
| Actions | Every action has owner, due date, and verification |
| Review | Responders and affected teams reviewed the draft |
| Privacy | Customer data and secrets removed or redacted |

## Gotchas

- Hindsight bias makes every decision look obvious. Judge with the information available at the time.
- A single root cause is usually incomplete. Ask what made the failure possible and what made it worse.
- "Human error" stops the analysis. Replace it with the guardrail that was missing.
- A timeline built from memory is fiction. Attach sources.
- Action item lists with 30 items never close. Prioritize a few systemic fixes.
- An action that says "improve monitoring" is not testable.
- A postmortem that only covers detection misses prevention.
- Customer impact can include trust and support load, not only revenue.
- Security incidents need legal and privacy review before publication.
- A near miss deserves a lighter postmortem, not no postmortem.
- If the same factor appears in three incidents, it is a systemic problem, not a one-off.
- Publishing without follow-up erodes trust. Track completion publicly.

## Output contract

```json
{
  "incident_id": "INC-2026-1201",
  "title": "Checkout API connection pool exhaustion",
  "severity": "SEV-2",
  "duration_minutes": 24,
  "impact": {"users": 18400, "failed_requests": 92000, "slo_burn": 0.31, "data_loss": false},
  "timeline": [
    {"ts": "2026-12-01T09:12:00Z", "event": "deploy started", "source": "ci-4821"}
  ],
  "contributing_factors": [
    {"type": "technical", "factor": "pool size not scaled with instance count"},
    {"type": "detection", "factor": "alert threshold set at 10% errors"}
  ],
  "went_well": ["rollback completed in 7 minutes", "runbook was current"],
  "actions": [
    {"action": "cap pool per instance", "owner": "platform", "due": "2026-12-15", "verification": "load test"}
  ],
  "status": "published"
}
```

## Checklist

- [ ] Evidence collected with sources.
- [ ] UTC timeline built.
- [ ] Impact quantified.
- [ ] Trigger and contributing factors separated.
- [ ] Detection and response gaps analyzed.
- [ ] Blameless language verified.
- [ ] Actions have owners, dates, and tests.
- [ ] Responders reviewed the draft.
- [ ] Sensitive data redacted.
- [ ] Actions ticketed and tracked.

## Related skills

- `distributed-trace-analysis` for the technical timeline.
- `ci-cd-failure-diagnosis` for deploy-related triggers.
- `operational-runbook-generation` for response improvements.
- `security-incident-response` for security-specific handling.
