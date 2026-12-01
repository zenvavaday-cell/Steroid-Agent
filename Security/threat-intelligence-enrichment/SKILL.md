---
name: threat-intelligence-enrichment
description: Enriches indicators and incidents with reputation, infrastructure, and campaign context from trusted sources. Use for detection and response.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: security
---

# Threat Intelligence Enrichment

## Overview

An indicator without context is a guess. A malicious IP could be a shared CDN, a scanner, or a command-and-control node. Enrichment adds reputation, infrastructure, campaign association, and internal exposure so an analyst can decide quickly.

The output is a confidence-weighted assessment, not a raw feed dump. Every source has a bias, a freshness, and a false-positive profile.

## When to use

- Triaging a SIEM alert with an IP, domain, hash, or URL.
- Investigating an incident for infrastructure links.
- Deciding whether to block an indicator.
- Reviewing a threat feed before ingesting it.
- Preparing a threat briefing for leadership.
- Hunting for related activity across the estate.

Do not block solely on a low-confidence or single-source indicator. Corroborate first.

## Workflow

### 1. Normalize the indicator

Classify the observable: IPv4/IPv6, domain, URL, file hash, email, certificate, or user agent. Defang it for sharing and record the first-seen and last-seen times.

```text
indicator: 203[.]0[.]113[.]44
type: ipv4
first_seen: 2026-11-28T14:02:00Z
source: SIEM alert A-2026-1201-0142
```

### 2. Enrich infrastructure

- ASN, organization, and country.
- Hosting type: cloud, bulletproof, residential, Tor, VPN.
- Passive DNS and historical resolutions.
- Certificate transparency and sibling domains.
- Ports and services observed.
- Geolocation and confidence.

```bash
whois 203.0.113.44
dig +short -x 203.0.113.44
curl -s "https://internetdb.shodan.io/203.0.113.44"
```

### 3. Check reputation across sources

Use several categories of sources and record each verdict with a timestamp.

| Source type | Example | Strength | Weakness |
| --- | --- | --- | --- |
| Vendor feed | Commercial TI | Curated | Lag, licensing |
| Community | AbuseIPDB, OTX | Broad | Noisy, gameable |
| Sandbox | Malware analysis | Behavioral | Evasion |
| Internal | Past incidents, blocks | Context | Limited scope |
| Certificate | CT logs | Infrastructure links | Indirect |

### 4. Correlate with campaigns and actors

Look for infrastructure overlap, shared certificates, malware families, and TTPs. A single IP is weak; a cluster of domains, hashes, and techniques is stronger.

```python
def confidence(sources):
    weights = {"vendor": 0.4, "sandbox": 0.3, "internal": 0.2, "community": 0.1}
    score = sum(weights[s["type"]] * s["score"] for s in sources)
    return round(min(score, 1.0), 2)
```

### 5. Assess internal exposure

An indicator matters only if it touches your estate. Query logs for the indicator and related infrastructure.

```sql
SELECT ts, user, host, action
FROM proxy_logs
WHERE destination IN ('203.0.113.44', 'evil.example')
  AND ts >= now() - interval '30 days';
```

### 6. Decide the response

| Confidence | Exposure | Action |
| --- | --- | --- |
| High | Confirmed internal | Block, isolate, investigate |
| High | No internal hits | Block proactively, monitor |
| Medium | Internal hits | Investigate before blocking |
| Low | Any | Monitor, do not block broadly |

Record the decision and the rationale.

### 7. Share responsibly

Use a sharing protocol such as TLP. Defang indicators, remove victim data, and respect source licensing. Do not publish an indicator that identifies a customer.

### 8. Feed back

Update the detection rules, blocklists, and intelligence platform. Record which sources were useful and which produced false positives. Retire stale indicators on a schedule.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Normalization | Type, defang, and timestamps recorded |
| Infrastructure | ASN, hosting, DNS, and certificate checked |
| Reputation | At least two independent sources cited |
| Correlation | Campaign or actor links assessed |
| Exposure | Internal logs queried |
| Decision | Action matches confidence and exposure |
| Sharing | TLP and licensing respected |
| Freshness | Indicator age and expiry recorded |

## Gotchas

- A shared CDN or cloud IP can be flagged malicious because one tenant is bad.
- Community feeds are gameable and noisy. Weight them low.
- An indicator can be clean today and malicious tomorrow. Record the timestamp.
- Blocking a whole ASN or cloud range causes outages. Block narrowly.
- Passive DNS history reveals infrastructure that current DNS hides.
- Certificate transparency links can connect phishing domains to a campaign.
- Sandbox evasion means a clean result is not proof of safety.
- Old indicators lose value. Most campaigns rotate infrastructure quickly.
- A hit in logs may be a scanner or a false positive. Check the context.
- Sharing indicators can expose your investigation. Use TLP correctly.
- Enrichment APIs can leak the indicators you query. Check the privacy terms.
- A confidence score is not a probability unless it is calibrated.

## Output contract

```json
{
  "indicator": "203[.]0[.]113[.]44",
  "type": "ipv4",
  "first_seen": "2026-11-28T14:02:00Z",
  "infrastructure": {"asn": "AS64500", "org": "Example Hosting", "country": "NL", "hosting": "cloud"},
  "reputation": [
    {"source": "vendor-a", "verdict": "malicious", "score": 0.91, "ts": "2026-12-01T08:00:00Z"},
    {"source": "community-b", "verdict": "suspicious", "score": 0.55, "ts": "2026-12-01T07:30:00Z"}
  ],
  "correlation": {"campaign": "FIN-2026-11", "related_domains": ["evil.example"], "malware": "loader-x"},
  "internal_exposure": {"hits": 3, "hosts": ["ws-014"], "last_seen": "2026-12-01T09:41:00Z"},
  "confidence": 0.86,
  "action": "block at proxy and EDR; isolate ws-014; investigate user",
  "sharing": "TLP:AMBER",
  "expires": "2027-01-01"
}
```

## Checklist

- [ ] Indicator normalized and defanged.
- [ ] Infrastructure and hosting enriched.
- [ ] At least two reputation sources checked.
- [ ] Campaign and actor links assessed.
- [ ] Internal exposure queried.
- [ ] Confidence calculated with source weights.
- [ ] Response matches confidence and exposure.
- [ ] Sharing rules applied.
- [ ] Detection and blocklists updated.
- [ ] Expiry and retirement scheduled.

## Related skills

- `soc-alert-triage` for alert disposition.
- `phishing-email-analysis` for email indicators.
- `security-incident-response` for confirmed compromise.
- `vulnerability-triage` for exploitability context.
