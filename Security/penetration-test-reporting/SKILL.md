---
name: penetration-test-reporting
description: Structures authorized test findings with evidence, severity, reproduction, and remediation guidance. Use for pentest deliverables and retest tracking.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: security
---

# Penetration Test Reporting

## Overview

A penetration test report is a decision document. It tells the business what could be exploited, how, what it would cost, and what to fix first. A raw scanner dump is not a report. Neither is a list of findings without reproduction steps or business context.

The report must be accurate, reproducible, and safe to distribute. Every finding needs evidence, a severity rationale, an affected asset, and a remediation path. Every test needs scope, authorization, and a timeline.

## When to use

- Delivering an authorized internal or external penetration test.
- Reporting a red-team exercise or a cloud configuration assessment.
- Preparing a retest summary after remediation.
- Translating technical findings for executives and auditors.
- Documenting a bug bounty finding for a client.

Do not use for unauthorized testing. Scope and written authorization must exist before any test begins.

## Workflow

### 1. Confirm scope and authorization

Record the signed authorization, in-scope assets, excluded systems, test window, emergency contacts, and rules of engagement.

| Field | Example |
| --- | --- |
| Client | Example Corp |
| Authorization | SOW-2026-114, signed 2026-11-20 |
| In scope | `app.example.com`, `api.example.com`, staging |
| Out of scope | Production database, third-party SaaS |
| Window | 2026-12-01 08:00 to 2026-12-05 18:00 UTC |
| Emergency | security@example.com, +1-555-0100 |

Never test outside the scope, even if a vulnerability is obvious.

### 2. Record the methodology

State the frameworks and techniques used: OWASP WSTG, PTES, MITRE ATT&CK, NIST SP 800-115. Record tools, versions, and any limitations such as time-boxing or blocked paths.

### 3. Classify findings by severity

Use a consistent formula, not a gut feeling. CVSS v3.1 or v4.0 provides a base score; adjust with business context and exploitability.

| Severity | CVSS | Meaning |
| --- | --- | --- |
| Critical | 9.0-10.0 | Remote compromise of core systems or data |
| High | 7.0-8.9 | Significant data or privilege impact |
| Medium | 4.0-6.9 | Limited impact or requires preconditions |
| Low | 0.1-3.9 | Minor impact or hardening gap |
| Info | 0.0 | Observation, no direct risk |

Document any deviation from the base score and why.

### 4. Write a reproducible finding

Each finding follows one structure:

```markdown
## Finding: Stored XSS in profile bio

**Severity:** High (CVSS 8.1)
**Asset:** https://app.example.com/profile
**CWE:** CWE-79

### Summary
User-supplied bio HTML is rendered without sanitization, allowing script execution in other users' sessions.

### Evidence
- Request and response captured in `evidence/finding-03/request.txt`
- Screenshot of executed payload in `evidence/finding-03/proof.png`
- Affected accounts: 2 test accounts

### Reproduction
1. Sign in as user A.
2. Set bio to `<img src=x onerror=alert(document.domain)>`.
3. Sign in as user B and visit A's profile.
4. Script executes in B's session.

### Impact
An attacker can steal session tokens and perform actions as any user who views the profile.

### Remediation
Encode output, sanitize HTML with an allowlist, and set a restrictive CSP. Verify with a retest.
```

### 5. Protect sensitive evidence

Redact credentials, tokens, personal data, and customer records. Store evidence in an access-controlled location with a retention date. Do not include working exploits that could be misused outside the engagement.

### 6. Add the executive summary

One page: scope, test window, overall risk posture, the top three findings, and the recommended decisions. Avoid jargon and CVSS tables here. State what the business should do next.

### 7. Prioritize remediation

Group findings into immediate (0-7 days), short-term (30 days), and planned (90 days). Map each to an owner and a control. Include compensating controls for findings that cannot be fixed quickly.

### 8. Support retesting

Provide a retest checklist with the exact request or steps to verify each fix. Record the retest date, the result, and any residual risk. Close findings only with evidence.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Authorization | Signed scope on file before testing |
| Coverage | Every in-scope asset tested or excluded with reason |
| Severity | Consistent method with business context |
| Evidence | Reproduction steps and redacted artifacts per finding |
| Impact | Business consequence stated, not only technical detail |
| Remediation | Specific, testable guidance with owner |
| Privacy | No unnecessary PII or live credentials |
| Retest | Verification steps and results recorded |

## Gotchas

- A scanner output is not a penetration test. Validate and chain findings manually.
- CVSS alone ignores business context. Adjust and explain.
- Testing outside scope can be a crime, even with good intentions.
- Evidence with live credentials is a liability. Redact and rotate.
- A finding without reproduction steps cannot be fixed confidently.
- Severity inflation erodes trust. So does downplaying a real risk.
- A report that lists 200 low findings buries the critical one.
- Screenshots can contain PII or tokens in the background. Crop carefully.
- Retesting with a different payload can produce a false pass. Use the same test.
- Third-party components may be out of scope for testing but in scope for risk.
- A fix that blocks one payload may not fix the class. Recommend the root control.
- Reports are often shared widely. Write for the least technical reader who must act.

## Output contract

```json
{
  "engagement": "Example Corp external pentest",
  "authorization": "SOW-2026-114",
  "window": {"start": "2026-12-01T08:00:00Z", "end": "2026-12-05T18:00:00Z"},
  "scope": {"in": ["app.example.com", "api.example.com"], "out": ["prod-db", "third-party SaaS"]},
  "summary": {"critical": 1, "high": 3, "medium": 6, "low": 4, "overall_risk": "high"},
  "findings": [
    {
      "id": "F-03",
      "title": "Stored XSS in profile bio",
      "severity": "high",
      "cvss": 8.1,
      "cwe": "CWE-79",
      "asset": "https://app.example.com/profile",
      "evidence": ["evidence/finding-03/request.txt", "evidence/finding-03/proof.png"],
      "remediation": "Encode output, sanitize HTML allowlist, add CSP",
      "owner": "web-platform",
      "due": "2026-12-15"
    }
  ],
  "retest": {"date": "2026-12-18", "passed": ["F-03"], "residual": []}
}
```

## Checklist

- [ ] Signed authorization and scope on file.
- [ ] Rules of engagement and emergency contacts confirmed.
- [ ] Methodology and tools recorded.
- [ ] Severity method applied consistently.
- [ ] Every finding has evidence and reproduction steps.
- [ ] Business impact stated.
- [ ] Evidence redacted and access-controlled.
- [ ] Executive summary written for decision-makers.
- [ ] Remediation owners and dates assigned.
- [ ] Retest steps and results documented.

## Related skills

- `vulnerability-triage` for prioritizing a finding backlog.
- `threat-model-generation` for design-level risk context.
- `security-control-mapping` for mapping findings to controls.
- `security-incident-response` if a live compromise is discovered during testing.
