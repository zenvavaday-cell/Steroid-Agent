---
name: threat-model-generation
description: Builds STRIDE or data-flow threat models with assets, trust boundaries, threats, and mitigations. Use for design reviews and architecture risk assessments.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: security
---

# Threat Model Generation

## Overview

A threat model is a design artifact, not a checklist. It records what the system protects, where trust changes, what can go wrong at each boundary, and which control prevents or detects it. Done before implementation, it changes the design; done afterward, it explains the residual risk.

The discipline is enumerate first, score second. Walk the data flow, mark every trust boundary, apply STRIDE to each element and crossing, then rank. Scoring too early narrows attention to the loudest threat and hides coverage gaps.

## When to use

- Reviewing a new service, API, or data pipeline before implementation.
- Assessing a material architecture change: new auth path, tenant model, or third-party integration.
- Scoping a penetration test or preparing evidence for a security review.
- Reassessing a legacy system with no documented model.
- Evaluating a vendor or acquisition target's design.
- Do not use for a small bug fix or a one-line dependency bump; use `automated-pull-request-review` instead.

## Workflow

### 1. Fix scope and assumptions

Record the system name, version or commit, owner, environments, and explicit out-of-scope items. Collect the architecture diagram, API spec, data schema, deployment manifests, and auth configuration. Interview one engineer who owns the code and one who operates it.

State assumptions as testable sentences, for example "TLS terminates at the load balancer and is re-encrypted to the app" or "the admin console is reachable only through the VPN". An unstated assumption is an unmodeled attack path.

### 2. Inventory assets and data classes

| Asset ID | Asset | Classification | Stored in | Readers | Retention |
| --- | --- | --- | --- | --- | --- |
| A-1 | Invoice PDFs | Confidential | Object store | Billing service, finance | 7 years |
| A-2 | Session tokens | Secret | Redis | API only | 12 hours |
| A-3 | Audit events | Internal | Postgres | Security team | 1 year |

Include credentials, signing keys, PII, tenant identifiers, and anything whose tampering changes money or access. Classify by the harm from disclosure, modification, and loss.

### 3. Draw the data flow diagram with trust boundaries

Use four element types: external entity, process, data store, and data flow. Draw a boundary wherever the level of trust changes.

```mermaid
flowchart LR
  U[Browser] -->|HTTPS| LB[Load balancer]
  LB -->|HTTP| API[API service]
  API --> DB[(Postgres)]
  API --> Q[[Queue]]
  Q --> W[Worker]
  W --> S3[(Object store)]
  API -->|OIDC| IDP[External identity provider]
```

Typical boundaries: internet to edge, edge to cluster network, service to database, cluster to third-party API, and tenant to tenant. Label each boundary with the control that enforces it (WAF, mTLS, network policy, row-level security).

### 4. Enumerate threats with STRIDE

Apply the six categories to every element and every flow that crosses a boundary. Skip a category only with a written reason.

| STRIDE | Question for the element | Example threat |
| --- | --- | --- |
| Spoofing | Can the caller prove identity? | Forged JWT with `alg: none` |
| Tampering | Can data change in transit or at rest? | Worker rewrites invoice amount |
| Repudiation | Is the action attributable? | Admin deletes a tenant with no audit event |
| Information disclosure | Who can read it? | Object store URL guesses another tenant's file |
| Denial of service | What exhausts a shared resource? | Unbounded PDF render per request |
| Elevation of privilege | Can a lower role gain more? | Tenant ID taken from the request body |

Give each threat an ID (`T-001`), the element, the boundary, and a one-sentence scenario. "Malicious input" is not a threat; "an authenticated tenant sends another tenant's `invoice_id` and the API skips the ownership check" is.

### 5. Write abuse cases for the top threats

For each critical or high threat, write actor, precondition, steps, impact, and detection. Attack trees help when several paths reach the same asset.

```text
Goal: read another tenant's invoice
1. Obtain a valid session for tenant A.
2. Enumerate invoice IDs (sequential integers in the URL).
3. Request tenant B invoice with A's token.
4. Observe whether the response returns B's PDF.
```

### 6. Score and rank consistently

Use one rubric for the whole model. A simple likelihood x impact grid (1 to 5 each):

| Score | Priority | Expected handling |
| --- | --- | --- |
| 15 to 25 | Critical | Block release or add compensating control |
| 8 to 14 | High | Fix before general availability, owner and date |
| 4 to 7 | Medium | Schedule within the quarter |
| 1 to 3 | Low | Accept or monitor |

Record the rationale next to each score. A score without a reason cannot be defended in a review.

### 7. Define mitigations, owners, and verification

For every critical and high threat, specify control type (prevent, detect, respond), owner, due date, and the test or command that proves the control works. Prefer platform controls (gateway auth, tenant-scoped queries) over per-feature patches.

Example verification: "Integration test `test_cross_tenant_invoice_denied` expects HTTP 404 for a mismatched `tenant_id`, run in CI on every PR."

Store the model in the repository, for example `docs/security/threat-model.md`, and link it from the service README. Re-run it when a trust boundary, data class, or auth mechanism changes, and at least annually.

## Validation

- Every external entity, process, and data store in the architecture appears in the diagram.
- Every trust boundary has at least one threat, or a written justification that none applies.
- Every critical and high threat has a named owner, a mitigation, and a verification method.
- Threat IDs are unique and referenced by tickets or tests where a fix exists.
- A reviewer who did not author the model has read it and signed off.
- Assumptions are still true as of the review date.
- Accepted risks have an owner and an expiry date no later than 12 months out.

## Gotchas

- Boxes without trust boundaries produce a diagram, not a model. Mark the boundaries first.
- Applying all six STRIDE letters to every element creates noise. Justify skips instead of padding.
- Treating the internal network as trusted collapses most threats. Model lateral movement.
- Scoring before enumeration anchors the review on one scary scenario and hides the rest.
- Generic threats cannot be tested. Tie each one to a flow, an asset, and an observable effect.
- Mitigations without verification never get implemented. Name the test or query.
- Third-party webhooks and callbacks are frequently omitted. Model inbound and outbound calls.
- STRIDE does not cover privacy or business-logic abuse well. Add a LINDDUN or abuse-case pass for those.
- The model drifts after the design changes. Attach it to the repo and re-review on boundary changes.
- A document that lists only existing controls is an audit, not a design review. Include unmitigated threats.
- Do not put production secrets, customer records, or unpatched exploit details in the model.

## Output contract

```json
{
  "system": "billing-api",
  "version": "commit 4f2a1c",
  "owner": "payments",
  "scope": {"in": ["invoice API", "PDF worker"], "out": ["marketing site"]},
  "assumptions": ["TLS is terminated at the load balancer and re-encrypted to the app"],
  "assets": [{"id": "A-1", "name": "invoice PDFs", "classification": "confidential", "store": "object store"}],
  "trust_boundaries": [{"id": "TB-1", "from": "internet", "to": "api", "control": "WAF and OIDC"}],
  "threats": [
    {
      "id": "T-001",
      "element": "API",
      "stride": "Elevation of privilege",
      "boundary": "TB-2",
      "scenario": "Tenant sends another tenant's invoice_id and the API skips the ownership check",
      "likelihood": 4,
      "impact": 5,
      "score": 20,
      "priority": "critical",
      "mitigation": "Scope every query by tenant_id from the session and add a regression test",
      "control_type": "prevent",
      "owner": "payments",
      "due": "2026-12-15",
      "verification": "test_cross_tenant_invoice_denied in CI"
    }
  ],
  "accepted_risks": [{"id": "T-004", "reason": "requires physical access", "owner": "ciso", "expires": "2027-03-01"}]
}
```

## Checklist

- [ ] Scope, version, owner, and out-of-scope items recorded.
- [ ] Assumptions written as testable statements.
- [ ] Assets inventoried with data classifications.
- [ ] Data flow diagram includes external entities, processes, stores, and flows.
- [ ] Every trust boundary labeled with its enforcing control.
- [ ] STRIDE applied per element with justified skips.
- [ ] Abuse cases written for top threats.
- [ ] Threats scored with one consistent rubric and rationale.
- [ ] Critical and high threats have owner, date, and verification.
- [ ] Independent reviewer sign-off recorded.
- [ ] Accepted risks have an owner and expiry.
- [ ] Model stored in the repo and linked from the service README.

## Related skills

- `security-control-mapping` to map mitigations to SOC 2, ISO 27001, or NIST controls.
- `penetration-test-reporting` to turn model threats into test scope and findings.
- `cloud-iam-policy-review` to review the identity and trust paths identified at boundaries.
- `container-image-hardening` to cover the runtime boundary for containerized services.
