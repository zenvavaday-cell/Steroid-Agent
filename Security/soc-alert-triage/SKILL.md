---
name: soc-alert-triage
description: Triages SIEM alerts with enrichment, severity, false-positive analysis, and escalation evidence. Use for SOC operations and incident intake.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: security
---

# SOC Alert Triage

## Overview

SOC triage turns an alert into a decision: close as benign, escalate as an incident, or tune the detection. The work is evidence-driven and time-bounded. Most alerts are noise, but the cost of missing one real intrusion is high, so triage must be consistent and auditable.

The output is not "looks fine." It is a disposition with evidence, a rationale, and the detection quality feedback that improves the next alert.

## When to use

- A SIEM, EDR, or cloud detection rule fires.
- A threat intelligence feed matches an asset.
- A user reports a suspicious email or login.
- An analyst needs to decide whether to open an incident.
- Reviewing a detection rule's false-positive rate.

Do not use for an active confirmed breach. Escalate to incident response immediately.

## Workflow

### 1. Read the alert definition

Understand what the rule detects, its data source, its logic, and its known blind spots. A rule named "suspicious login" can mean anything.

| Field | Example |
| --- | --- |
| Rule | `AAD-0021 impossible travel` |
| Source | Entra ID sign-in logs |
| Logic | two successful sign-ins > 500 km apart within 60 min |
| Severity | Medium |
| Known FP | VPN egress, mobile carrier switching |

### 2. Validate the alert fired correctly

Check the raw event, the timestamp, and the entity. Confirm the rule is not misfiring on a parsing error or a duplicate.

```text
alert_id: A-2026-1201-0142
entity: alice@example.com
events: 2 sign-ins, 09:12 UTC Seattle, 09:41 UTC Frankfurt
source_ip: 203.0.113.44, 198.51.100.7
```

### 3. Enrich the entity and context

- Identity: role, department, privileged access, recent HR events.
- Device: managed or unmanaged, EDR status, compliance.
- Network: VPN, proxy, known egress, geolocation, ASN.
- Threat intel: IP reputation, known campaign, malware association.
- History: prior alerts, prior incidents, baseline behavior.

```bash
# Example enrichment queries
whois 203.0.113.44
dig -x 198.51.100.7
```

### 4. Test benign explanations first

List the plausible benign causes and check each with evidence. For impossible travel: VPN, carrier IP change, remote desktop, shared account, travel booking.

| Hypothesis | Evidence to check | Result |
| --- | --- | --- |
| Corporate VPN | VPN logs for the same user | No match |
| Personal travel | Calendar, travel request | No record |
| Shared credential | Concurrent sessions from other locations | Yes, 3 sessions |

### 5. Assess malicious indicators

- Successful authentication after failures.
- MFA bypass or fatigue.
- New device or new application consent.
- Mailbox rule creation or forwarding.
- Privilege escalation or role assignment.
- Data download or exfiltration pattern.
- Lateral movement or command execution.

### 6. Assign a disposition

| Disposition | When | Next step |
| --- | --- | --- |
| True positive, benign | Authorized activity | Document and close |
| True positive, malicious | Evidence of compromise | Open incident, contain |
| False positive | Rule logic or data error | Tune the rule |
| Inconclusive | Insufficient data | Escalate to Tier 2 with gaps listed |

### 7. Document the evidence

Record the alert ID, the queries run, the evidence found, the disposition, the analyst, and the time. A closure without evidence cannot be reviewed or audited.

### 8. Feed back into detection

Every false positive is a tuning opportunity. Every true positive should update a detection gap analysis. Track rule precision and mean time to triage.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Rule understanding | Detection logic and blind spots documented |
| Validation | Raw event confirmed and deduplicated |
| Enrichment | Identity, device, network, and intel checked |
| Benign hypotheses | Each tested with evidence |
| Disposition | One of the four categories with rationale |
| Escalation | Incident opened with evidence package |
| Documentation | Alert ID, queries, and analyst recorded |
| Feedback | Rule tuning or gap logged |

## Gotchas

- Closing an alert without checking the raw event hides parsing errors.
- Geolocation is approximate. IP databases disagree and VPNs distort location.
- Impossible travel is usually a VPN or carrier change, but not always.
- A successful MFA prompt can be an attacker with a stolen session.
- Alert fatigue leads to rubber-stamping. Sample closed alerts for quality.
- Duplicate alerts from multiple rules inflate incident counts. Correlate by entity.
- Enrichment data can be stale. Check the timestamp.
- An unmanaged device is a risk signal, not proof of compromise.
- Attackers can live off legitimate tools. Absence of malware is not absence of intrusion.
- Escalating everything destroys trust in the SOC. Escalate with evidence.
- Tuning a rule to reduce noise can blind it to the real attack. Test both directions.
- Time zone errors make timelines incoherent. Normalize to UTC.

## Output contract

```json
{
  "alert_id": "A-2026-1201-0142",
  "rule": "AAD-0021 impossible travel",
  "entity": "alice@example.com",
  "events": [
    {"ts": "2026-12-01T09:12:00Z", "ip": "203.0.113.44", "geo": "Seattle", "result": "success"},
    {"ts": "2026-12-01T09:41:00Z", "ip": "198.51.100.7", "geo": "Frankfurt", "result": "success"}
  ],
  "enrichment": {"vpn": false, "managed_device": true, "mfa": "satisfied", "ip_reputation": "unknown"},
  "benign_hypotheses": [{"hypothesis": "travel", "evidence": "no travel record", "result": "rejected"}],
  "disposition": "true_positive_malicious",
  "severity": "high",
  "incident": "INC-2026-1201-03",
  "actions": ["revoke sessions", "reset credentials", "notify user"],
  "analyst": "tier1-a",
  "duration_minutes": 14
}
```

## Checklist

- [ ] Alert rule and blind spots understood.
- [ ] Raw event validated and deduplicated.
- [ ] Entity and context enriched.
- [ ] Benign hypotheses tested with evidence.
- [ ] Malicious indicators checked.
- [ ] Disposition assigned with rationale.
- [ ] Incident opened if malicious.
- [ ] Evidence and queries documented.
- [ ] Rule tuning or detection gap logged.
- [ ] Timestamps normalized to UTC.

## Related skills

- `security-incident-response` for confirmed incidents.
- `phishing-email-analysis` for email-borne alerts.
- `threat-intelligence-enrichment` for indicator context.
- `vulnerability-triage` for exploitability assessment.
