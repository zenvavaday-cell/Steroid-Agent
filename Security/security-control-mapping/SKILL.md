---
name: security-control-mapping
description: Maps security controls to SOC 2, ISO 27001, or NIST frameworks and identifies evidence gaps. Use for audits and compliance readiness.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: security
---

# Security Control Mapping

## Overview

Control mapping connects what the organization actually does to what a framework requires. It is the backbone of an audit: each requirement needs an owner, an implemented control, and evidence that the control operated over the audit period.

A mapping spreadsheet with green checkmarks is not assurance. The useful artifact links requirement to control to evidence to test result, and exposes the gaps where a control exists on paper but not in practice.

## When to use

- Preparing for a SOC 2 Type II, ISO 27001, or NIST assessment.
- Responding to a customer security questionnaire.
- Consolidating controls across multiple frameworks.
- Mapping a new product or acquisition into the control environment.
- Reviewing control coverage after an incident or audit finding.
- Prioritizing remediation by framework impact.

Do not treat one framework's certification as proof of another. Map explicitly.

## Workflow

### 1. Choose the frameworks and scope

Record the framework versions, the trust services criteria or annex controls in scope, the systems and locations covered, and the audit period.

| Framework | Version | Scope |
| --- | --- | --- |
| SOC 2 | 2022 TSC | Security, availability |
| ISO 27001 | 2022 | Entire ISMS |
| NIST CSF | 2.0 | Critical services |

### 2. Inventory existing controls

Collect controls from policies, runbooks, system configurations, tickets, and interviews. Give each a stable ID.

| ID | Control | Type | Owner | Frequency |
| --- | --- | --- | --- | --- |
| AC-01 | SSO with MFA for all workforce | Preventive | IT | Continuous |
| AC-02 | Quarterly access review | Detective | Security | Quarterly |
| CM-01 | Infrastructure as code with review | Preventive | Platform | Continuous |
| IR-01 | Incident response plan and drill | Corrective | Security | Annual |

### 3. Map controls to requirements

Many-to-many is normal. One control can satisfy several requirements, and one requirement may need several controls.

```text
ISO A.5.15 (access control)  <- AC-01, AC-02
ISO A.8.9  (configuration)   <- CM-01
SOC2 CC7.3 (incident eval)    <- IR-01
NIST PR.AA-05 (identity)      <- AC-01
```

Use a consistent mapping table with a rationale column. "Partially meets" must state what is missing.

### 4. Assign evidence per control

Evidence must prove operation across the period, not just existence.

| Evidence type | Example | Proves |
| --- | --- | --- |
| Configuration export | IdP MFA policy | Control is configured |
| Population and sample | All users + 25 sampled | Control applied broadly |
| Ticket or log | Access review sign-off | Control operated |
| Screenshot with date | Backup restore test | Point-in-time operation |
| Report | Penetration test summary | Independent validation |

Store evidence with a source, a date range, and a custodian. An unsigned screenshot is weak evidence.

### 5. Assess design and operating effectiveness

Design effectiveness asks whether the control would meet the requirement if operated as designed. Operating effectiveness asks whether it actually operated consistently. Separate the two ratings.

| Rating | Meaning |
| --- | --- |
| Effective | Design and operation meet the requirement |
| Gap | Control missing or not operating |
| Partial | Operates with exceptions or limited scope |
| Not tested | Evidence unavailable |

### 6. Identify and rank gaps

For each gap, record the requirement, the missing control, the risk, the remediation, the owner, and the target date. Rank by audit impact and risk, not by ease.

```python
def gap_priority(gap):
    impact = {"critical": 4, "high": 3, "medium": 2, "low": 1}[gap["impact"]]
    likelihood = {"likely": 3, "possible": 2, "unlikely": 1}[gap["likelihood"]]
    return impact * likelihood
```

### 7. Build the crosswalk

A crosswalk lets one control set satisfy several frameworks. Maintain it as a living artifact and update it when frameworks or controls change.

### 8. Review and attest

Have control owners confirm the mapping and evidence. Have internal audit or an independent assessor sample-test the high-risk controls. Record exceptions and management responses.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Scope | Frameworks, versions, systems, and period documented |
| Inventory | Every control has an ID, owner, type, and frequency |
| Mapping | Every in-scope requirement mapped or marked as a gap |
| Evidence | Each control has dated, sourced evidence |
| Testing | Design and operating effectiveness assessed separately |
| Gaps | Ranked with owner, remediation, and date |
| Attestation | Owners confirmed and independent sampling done |
| Traceability | Requirement to control to evidence is navigable |

## Gotchas

- A policy document proves design intent, not operation.
- Evidence from outside the audit period is not sufficient.
- Sampling must cover the population, including terminated users and exceptions.
- One control can fail a requirement even if another control passes it.
- Framework crosswalks drift when a standard is updated.
- "Compensating control" must actually cover the same risk, not a nearby one.
- Screenshots without dates and sources are weak evidence.
- Control owners who do not know they own a control will not operate it.
- Automated controls need change-management evidence for the automation itself.
- A gap marked "accepted risk" still needs an owner and a review date.
- Auditor sample requests are usually broader than the team expects. Pre-build evidence packs.
- Certification is a point in time; Type II covers a period.

## Output contract

```json
{
  "organization": "Example Corp",
  "frameworks": ["SOC2-2022", "ISO27001-2022"],
  "period": {"start": "2026-01-01", "end": "2026-12-31"},
  "controls": [
    {
      "id": "AC-01",
      "name": "SSO with MFA",
      "owner": "IT",
      "type": "preventive",
      "requirements": ["SOC2 CC6.1", "ISO A.5.15", "NIST PR.AA-05"],
      "evidence": ["idp_mfa_policy_2026-12-01.pdf", "user_population_2026-11.csv"],
      "design": "effective",
      "operating": "effective",
      "exceptions": 0
    }
  ],
  "gaps": [
    {
      "requirement": "SOC2 CC7.4",
      "gap": "no tested incident response plan for cloud provider outage",
      "impact": "high",
      "likelihood": "possible",
      "owner": "security",
      "remediation": "tabletop exercise by 2027-02-28",
      "status": "open"
    }
  ],
  "coverage": {"mapped": 118, "total": 124, "gaps": 6}
}
```

## Checklist

- [ ] Framework versions and scope documented.
- [ ] Control inventory complete with owners.
- [ ] Every requirement mapped or flagged as a gap.
- [ ] Evidence is dated, sourced, and within the period.
- [ ] Design and operating effectiveness assessed separately.
- [ ] Gaps ranked and assigned.
- [ ] Crosswalk maintained across frameworks.
- [ ] Control owners attested.
- [ ] Independent sampling performed for high-risk controls.
- [ ] Exceptions and accepted risks recorded with review dates.

## Related skills

- `cloud-iam-policy-review` for access control evidence.
- `vulnerability-triage` for vulnerability management controls.
- `security-incident-response` for incident response evidence.
- `thematic-regulatory-compliance-diffing` for tracking framework changes.
