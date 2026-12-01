---
name: ai-governance-policy-review
description: Assesses AI use cases against governance policies, risk tiers, disclosure, and human oversight requirements. Use for AI inventory and launch reviews.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: legal-compliance
---

# AI Governance Policy Review

## Overview

AI governance turns principles into decisions: which uses are allowed, what risk tier applies, what controls are required, and who approves. A policy that says "use AI responsibly" cannot be enforced. A review must classify the use case, map it to obligations, and produce an approval with conditions.

The review covers purpose, data, model, users, impact, transparency, human oversight, and monitoring. It should be proportionate: a spam filter and a credit decision are not the same risk.

## When to use

- Adding an AI feature or a third-party model to a product.
- Deploying AI in an internal workflow that affects people.
- Assessing a vendor's AI service.
- Building an AI inventory or register.
- Preparing for a regulation or a customer audit.
- Reviewing a model after a material change or incident.

Do not treat this as legal advice. Escalate high-risk or regulated uses to counsel.

## Workflow

### 1. Describe the use case

Record the purpose, the users, the affected people, the model, the data, the outputs, and the decisions the output influences.

| Field | Example |
| --- | --- |
| Use case | Resume screening assistant |
| Users | Recruiters |
| Affected | Job applicants |
| Model | Vendor LLM + custom ranker |
| Output | Ranked shortlist |
| Decision | Who gets an interview |

### 2. Classify the risk tier

Use a documented rubric. Consider impact on rights, access to opportunities, safety, financial harm, and vulnerable groups.

| Tier | Criteria | Approval |
| --- | --- | --- |
| Minimal | No material effect on people | Team lead |
| Limited | Low-stakes recommendation | Product + privacy |
| High | Employment, credit, education, health, safety | AI review board + counsel |
| Prohibited | Social scoring, manipulative exploitation, certain biometric uses | Not approved |

### 3. Map obligations

| Obligation | Question | Evidence |
| --- | --- | --- |
| Lawful basis | Is there a legal basis for the data and use? | Privacy assessment |
| Transparency | Are users told they interact with AI? | UI copy, notice |
| Human oversight | Can a person review or override? | Workflow, logs |
| Explainability | Can the decision be explained? | Model card, reason codes |
| Fairness | Is bias tested across groups? | Evaluation report |
| Data rights | Can access and deletion be honored? | Data map, process |
| Security | Is the model and data protected? | Threat model, controls |
| Vendor | Are terms, retention, and training use acceptable? | Contract review |

### 4. Test the claims

Do not accept "human in the loop" without evidence. Check whether the reviewer has the time, information, authority, and incentive to override.

```text
claim: recruiters review every shortlist
test: sample 20 decisions; measure review time, override rate, and rationale recorded
result: 18/20 reviewed in under 30 seconds; 0 overrides; no rationale
finding: oversight is nominal, not effective
```

### 5. Assess vendor and data flows

Confirm where data is stored, whether it is used for training, how long it is retained, and which subprocessors are involved. Check the contract for AI-specific terms.

### 6. Define conditions and controls

Approval can be conditional: limited scope, a disclosure, a monitoring plan, a bias test before launch, or a human decision requirement.

### 7. Document the decision

Produce a record with the tier, the obligations, the evidence, the conditions, the approver, and the review date. Store it in the AI inventory.

### 8. Monitor and re-review

Set triggers for re-review: model change, new data, new population, incident, or regulatory change. Monitor performance, drift, complaints, and overrides.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Inventory | Use case, owner, and model recorded |
| Tier | Classification follows the rubric |
| Obligations | Each applicable obligation mapped to evidence |
| Oversight | Human review tested for effectiveness |
| Vendor | Data use, retention, and training terms reviewed |
| Conditions | Controls and scope limits documented |
| Approval | Correct approver signed off |
| Monitoring | Metrics and re-review triggers set |

## Gotchas

- "Human in the loop" can be a rubber stamp. Test time, authority, and overrides.
- A vendor's "we don't train on your data" claim needs contract language, not a marketing page.
- Aggregate accuracy can hide harm to a subgroup.
- An AI feature can be high-risk even if the model is simple, because of the decision it influences.
- Prohibited uses may be disguised as pilots. Check the actual decision.
- Notice buried in a privacy policy may not satisfy transparency.
- Removing a human decision to speed up processing can change the risk tier.
- Model updates can invalidate an approval. Treat material changes as new reviews.
- Employee-facing AI can affect workers and requires the same scrutiny.
- An approval without monitoring is a one-time snapshot.
- Regulators may require records years later. Retain the decision file.
- Legal review is required for high-risk and regulated uses. Do not self-approve.

## Output contract

```json
{
  "use_case": "resume screening assistant",
  "owner": "talent-acquisition",
  "tier": "high",
  "affected": ["job applicants"],
  "obligations": [
    {"name": "human oversight", "evidence": "recruiter review step", "status": "conditional"},
    {"name": "fairness", "evidence": "bias test by gender and age", "status": "pass"},
    {"name": "transparency", "evidence": "candidate notice", "status": "gap"}
  ],
  "vendor": {"trains_on_data": false, "retention_days": 30, "contract_reviewed": true},
  "conditions": ["add candidate notice", "limit to ranking, not rejection", "quarterly bias audit"],
  "approver": "ai-review-board",
  "decision": "approved_with_conditions",
  "review_date": "2027-03-01",
  "triggers": ["model change", "new region", "complaint"]
}
```

## Checklist

- [ ] Use case, users, and affected people described.
- [ ] Risk tier assigned with the rubric.
- [ ] Applicable obligations mapped to evidence.
- [ ] Human oversight tested for effectiveness.
- [ ] Vendor data use and retention confirmed.
- [ ] Bias and performance evaluated.
- [ ] Conditions and scope limits documented.
- [ ] Correct approver signed off.
- [ ] Decision stored in the AI inventory.
- [ ] Monitoring and re-review triggers set.

## Related skills

- `model-card-generation` for documenting model behavior.
- `privacy-policy-gap-analysis` for data-use compliance.
- `data-processing-agreement-review` for vendor terms.
- `confidence-threshold-output-gating` for human review routing.
