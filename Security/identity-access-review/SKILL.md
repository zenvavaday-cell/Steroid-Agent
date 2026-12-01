---
name: identity-access-review
description: Runs periodic access reviews across applications, roles, and privileged accounts with attestation evidence. Use for IAM governance and audit readiness.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: security
---

# Identity Access Review

## Overview

An access review verifies that every identity has the access it needs and nothing more. It is a control, not a report: reviewers must make an explicit keep, change, or revoke decision for each entitlement, and the organization must act on those decisions with evidence.

The hardest part is scope. Reviews often cover application roles but miss service accounts, shared credentials, cloud roles, and indirect access through groups.

## When to use

- Quarterly or annual access certification.
- After a reorganization, acquisition, or major role change.
- Before an audit or a customer security assessment.
- After a privileged access incident.
- Onboarding a new application into the identity governance program.
- Reviewing orphaned or dormant accounts.

Do not run a review without a defined population and a reviewer who can actually judge the access.

## Workflow

### 1. Define the review population

Include human identities, service accounts, machine identities, and federated roles. Exclude system accounts only with a documented reason.

| Population | Count | Reviewer |
| --- | --- | --- |
| Employees | 1,240 | Manager |
| Contractors | 180 | Sponsor |
| Service accounts | 95 | Application owner |
| Privileged roles | 42 | Security |
| Cloud admin roles | 28 | Platform lead |

### 2. Collect entitlements from every source

Pull from the IdP, applications, cloud providers, databases, and on-prem systems. Normalize to a common schema.

```sql
SELECT identity_id, application, role, granted_at, last_used_at, grant_source
FROM entitlements
WHERE status = 'active';
```

If an application has no API, use a certified export and record the collection date.

### 3. Identify risk signals

Flag entitlements that need extra scrutiny:

- Privileged or admin roles.
- Access not used in 90 days.
- Access granted outside the approval workflow.
- Segregation-of-duties conflicts.
- Dormant or orphaned accounts.
- Shared accounts with no individual owner.
- External or federated identities.
- Access to sensitive data classifications.

### 4. Prepare reviewer packets

Give each reviewer a scoped list with context: identity, role, business justification, last use, and risk flags. Do not send the entire entitlement dump.

```json
{
  "reviewer": "manager@example.com",
  "campaign": "2026-Q4",
  "items": [
    {
      "identity": "alice@example.com",
      "application": "payments-admin",
      "role": "approver",
      "last_used": "2026-11-28",
      "flags": ["privileged"],
      "decision": null
    }
  ]
}
```

### 5. Require explicit decisions

Every item gets `keep`, `revoke`, `modify`, or `escalate`. A non-response is not approval. Set a deadline and escalate overdue items to the reviewer's manager.

### 6. Execute changes

Route revocations through the normal change process, with a ticket and an effective date. Remove group memberships, roles, keys, and sessions. Verify the change in the target system.

```bash
# Example: remove a user from a privileged group
aws iam remove-user-from-group --group-name Admins --user-name alice
```

### 7. Verify and close

Sample the completed changes and confirm the entitlement is gone. Reconcile the review population to the source systems. Record who approved, what changed, and when.

### 8. Report and improve

Report completion rate, revocation count, exceptions, and overdue items. Feed recurring issues into role design, joiner-mover-leaver automation, and least-privilege policy.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Population | All identity types and systems included |
| Completeness | Entitlements reconcile to source systems |
| Reviewers | Each item has a qualified reviewer |
| Decisions | Explicit decision for every item |
| Execution | Revocations applied and verified |
| Evidence | Approvals, tickets, and timestamps retained |
| Exceptions | Documented with owner and expiry |
| Metrics | Completion and revocation rates reported |

## Gotchas

- A review that only covers employees misses service accounts, which often have the broadest access.
- Non-response must not default to keep. That defeats the control.
- Managers often approve without context. Provide last-use and risk flags.
- Group nesting hides indirect access. Expand memberships.
- Revoking a role without killing the session leaves access active.
- Shared accounts cannot be attested to an individual. Eliminate or document them.
- Orphaned accounts from departed users survive when HR and IT are not integrated.
- Cloud roles and policies can grant access that the IdP review never sees.
- Emergency access accounts need a separate, tighter review.
- Re-certifying the same excessive access every quarter normalizes it. Challenge the role design.
- A completed review with no revocations may indicate rubber-stamping.
- Evidence must survive employee turnover. Store it centrally.

## Output contract

```json
{
  "campaign": "2026-Q4",
  "scope": {"identities": 1583, "applications": 42, "entitlements": 21400},
  "reviewers": 96,
  "decisions": {"keep": 19820, "revoke": 1210, "modify": 240, "escalate": 130},
  "execution": {"revoked": 1188, "pending": 22, "verified": 1180},
  "risk_findings": [
    {"type": "dormant_privileged", "identity": "bob@example.com", "action": "revoked"}
  ],
  "exceptions": [{"identity": "svc-backup", "reason": "no interactive owner", "expires": "2027-03-31"}],
  "metrics": {"completion_rate": 0.98, "revocation_rate": 0.057, "overdue": 34},
  "evidence": ["campaign-2026q4-approvals.csv", "revocation-tickets.csv"]
}
```

## Checklist

- [ ] Population includes humans, services, and machine identities.
- [ ] Entitlements collected from every system.
- [ ] Risk flags applied.
- [ ] Reviewer packets scoped with context.
- [ ] Explicit decision required for every item.
- [ ] Overdue items escalated.
- [ ] Revocations executed and verified.
- [ ] Population reconciled after the campaign.
- [ ] Evidence stored centrally.
- [ ] Metrics reported and improvements identified.

## Related skills

- `linux-user-group-administration` for host-level access.
- `cloud-iam-policy-review` for cloud role analysis.
- `security-control-mapping` for access review evidence.
- `secrets-scanning-remediation` for service-account credential hygiene.
