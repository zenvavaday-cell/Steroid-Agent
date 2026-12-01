---
name: data-processing-agreement-review
description: Reviews DPAs for controller and processor roles, subprocessors, transfer mechanisms, security terms, and breach notice. Use for vendor and privacy reviews.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: legal-compliance
---

# Data Processing Agreement Review

## Overview

A data processing agreement (DPA) allocates privacy obligations between a controller and a processor. The review checks that the roles are correct, the processing is described, the security and breach terms are workable, subprocessors are controlled, and cross-border transfers have a valid mechanism.

A DPA that copies a template without matching the actual service creates gaps that surface in an audit or a breach.

## When to use

- Onboarding a vendor that processes personal data.
- Renewing or renegotiating an existing vendor contract.
- Reviewing a customer's DPA as a processor.
- Adding a subprocessor or a new data flow.
- Responding to a privacy audit or a data subject request.
- Assessing a cloud or AI service.

Do not sign a DPA without reading the security annex and the subprocessor list. Escalate novel or high-risk terms to counsel.

## Workflow

### 1. Confirm the roles

Determine who is the controller, the processor, and any joint controller. The role determines the obligations.

| Party | Role | Evidence |
| --- | --- | --- |
| Customer | Controller | Determines purpose and means |
| Vendor | Processor | Processes on documented instructions |
| Subprocessor | Processor | Engaged by the vendor |

If the vendor uses data for its own purposes, it may be a controller for that processing. That needs a separate basis and disclosure.

### 2. Describe the processing

The DPA should specify the subject matter, duration, nature, purpose, data categories, and data subject categories. Vague descriptions make the agreement unenforceable.

```text
subject: customer support ticketing
duration: term + 30 days
data: name, email, ticket content
subjects: customers and support agents
purpose: resolve support requests
```

### 3. Check the processor obligations

| Clause | What to verify |
| --- | --- |
| Instructions | Processes only on documented instructions |
| Confidentiality | Personnel bound by confidentiality |
| Security | Appropriate technical and organizational measures |
| Assistance | Supports data subject rights and DPIAs |
| Breach | Notifies without undue delay with required details |
| Deletion | Deletes or returns data at termination |
| Audit | Allows audits or provides reports |
| Liability | Allocation and caps are acceptable |

### 4. Review subprocessors

Get the current list, the location, and the services. Check for a general authorization with notice and objection rights, or specific authorization.

```text
subprocessor: Example Cloud, eu-west-1, hosting
notice: 30 days for new subprocessors
objection: customer may terminate affected services
```

### 5. Verify transfer mechanisms

For cross-border transfers, identify the mechanism: adequacy decision, standard contractual clauses, or another valid tool. Check that the clauses match the current version and that a transfer impact assessment exists.

```text
transfer: EU -> US
mechanism: EU SCCs Module 2 (2021/914)
supplementary: encryption at rest, access controls
assessment: TIA dated 2026-10-15
```

### 6. Assess security and breach terms

The security annex should be specific enough to audit: encryption, access control, logging, vulnerability management, and incident response. Breach notice should include a timeline, a contact, and the information required.

| Term | Weak | Stronger |
| --- | --- | --- |
| Breach notice | "reasonable time" | "without undue delay and within 48 hours" |
| Security | "industry standard" | Named controls and certifications |
| Audit | "on request" | Annual report + audit on material change |
| Deletion | "may delete" | "shall delete and certify within 30 days" |

### 7. Check the commercial terms

Review liability caps, indemnities, insurance, and termination for breach. A privacy breach can exceed a general liability cap. Escalate.

### 8. Record the decision and obligations

Summarize the gaps, the risks, the requested changes, and the approval. Track renewal dates, subprocessor notices, and transfer review dates. Store the signed DPA with the vendor record.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Roles | Controller, processor, and joint roles correct |
| Processing | Subject, duration, data, and purpose described |
| Obligations | Processor duties complete and workable |
| Subprocessors | List current, notice and objection rights present |
| Transfers | Valid mechanism and assessment on file |
| Security | Annex specific and auditable |
| Breach | Timeline and content requirements defined |
| Commercial | Liability and termination reviewed |
| Records | Signed DPA and decision stored |

## Gotchas

- A vendor that uses data for model training may be a controller for that use. Check.
- "Industry standard" security is unmeasurable. Require named controls.
- A subprocessor list that is a URL can change without notice. Require notification.
- SCCs alone may not be enough after a transfer impact assessment.
- A breach notice of "reasonable time" can be too slow for regulatory deadlines.
- Audit rights that require a commercial negotiation are not audit rights.
- Deletion at termination must include backups and derived data.
- Liability caps often exclude privacy breaches or are too low to cover them.
- A DPA does not cure an unlawful data flow. Check the basis first.
- Customer DPAs may impose terms the vendor cannot meet. Reconcile both sides.
- Data subject requests can arrive at the processor. The process must be testable.
- Retention schedules in the DPA must match the actual system behavior.

## Output contract

```json
{
  "vendor": "Example Support SaaS",
  "roles": {"customer": "controller", "vendor": "processor"},
  "processing": {"purpose": "support ticketing", "data": ["name", "email", "ticket content"], "duration": "term + 30 days"},
  "subprocessors": [{"name": "Example Cloud", "location": "eu-west-1", "notice_days": 30}],
  "transfers": {"route": "EU->US", "mechanism": "SCC 2021/914 Module 2", "tia": "2026-10-15"},
  "security": {"encryption": "AES-256 at rest, TLS 1.3", "audit": "SOC 2 Type II annual", "status": "acceptable"},
  "breach": {"notice_hours": 48, "contact": "security@vendor.example"},
  "gaps": ["deletion does not cover backups", "liability cap below privacy exposure"],
  "decision": "approve_with_changes",
  "owner": "privacy",
  "renewal": "2027-12-01"
}
```

## Checklist

- [ ] Controller and processor roles confirmed.
- [ ] Processing subject, duration, data, and purpose described.
- [ ] Processor obligations complete.
- [ ] Subprocessor list current with notice rights.
- [ ] Transfer mechanism and assessment on file.
- [ ] Security annex specific and auditable.
- [ ] Breach notice timeline and content defined.
- [ ] Deletion covers backups and derived data.
- [ ] Liability and termination reviewed.
- [ ] Signed DPA and decision stored with renewal date.

## Related skills

- `privacy-policy-gap-analysis` for notice and data-use compliance.
- `gdpr-data-subject-request` for request handling.
- `vendor-evaluation` for the broader procurement decision.
- `ai-governance-policy-review` for AI-specific vendor terms.
