---
name: cloud-security-posture-review
description: Audits cloud accounts against CIS benchmarks and common misconfigurations with prioritized remediation. Use for cloud security assessments.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: security
---

# Cloud Security Posture Review

## Overview

Cloud posture review finds the gap between how an account is configured and how it should be configured. The common failures are familiar: public storage, over-broad IAM, unencrypted volumes, open security groups, disabled logging, and stale keys. The work is to detect them at scale, rank by real exposure, and fix the root cause.

A scanner report of 4,000 findings is not a posture review. The output is a prioritized set of remediations with owners, evidence, and verification.

## When to use

- Assessing a new cloud account or acquisition.
- Preparing for a CIS benchmark or SOC 2 audit.
- Responding to a posture alert or a public exposure report.
- Reviewing a team's account before production launch.
- Setting up continuous posture monitoring.
- Investigating an unusual cloud spend or activity pattern.

Do not use a one-time scan as ongoing assurance. Posture drifts daily.

## Workflow

### 1. Define the scope and benchmarks

List accounts, regions, services, and the benchmark version. Exclude sandbox accounts explicitly and record why.

| Cloud | Account | Regions | Benchmark |
| --- | --- | --- | --- |
| AWS | prod-1234 | us-east-1, eu-west-1 | CIS AWS 3.0 |
| AWS | dev-5678 | us-east-1 | CIS AWS 3.0 (partial) |
| GCP | prod-analytics | global | CIS GCP 2.0 |

### 2. Enable the data sources

Use native tools first: AWS Security Hub, GCP Security Command Center, Azure Defender, plus a CSPM tool if available. Ensure CloudTrail, VPC flow logs, and config history are on, or the review lacks evidence.

```bash
aws securityhub get-findings --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}]}'
gcloud asset analyze-iam-policy --organization=123456789
```

### 3. Check the high-impact controls

| Area | Check | Why it matters |
| --- | --- | --- |
| Identity | Root MFA, no root access keys | Full account takeover |
| IAM | Wildcard actions, cross-account trust | Privilege escalation |
| Storage | Public buckets, missing encryption | Data exposure |
| Network | 0.0.0.0/0 on 22/3389/DB ports | Direct attack surface |
| Logging | CloudTrail, flow logs, config | Blind spots |
| Keys | Age, rotation, unused | Credential theft |
| Compute | Public IPs, IMDSv1, outdated AMIs | Initial access |
| Containers | Privileged pods, latest tags | Lateral movement |
| Backups | Versioning, immutability | Ransomware recovery |

### 4. Validate before reporting

Scanners produce false positives. Confirm each high-severity finding with the actual resource configuration and, where safe, an external check.

```bash
# Confirm a public bucket
aws s3api get-bucket-acl --bucket example-public
aws s3api get-public-access-block --bucket example-public

# Confirm an open security group
aws ec2 describe-security-groups --group-ids sg-0123 \
  --query 'SecurityGroups[].IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]]'
```

### 5. Rank by exposure and blast radius

A public bucket with customer data outranks an unencrypted dev volume. Score each finding by data sensitivity, internet exposure, privilege, and exploitability.

| Finding | Exposure | Data | Privilege | Priority |
| --- | --- | --- | --- | --- |
| Public bucket with PII | Internet | High | N/A | P0 |
| Root access key active | Internet | Full | Root | P0 |
| SSH open to world | Internet | Medium | Shell | P1 |
| Unencrypted dev disk | Internal | Low | N/A | P3 |

### 6. Remediate the root cause

Fix the configuration and the process that allowed it. Add a preventive control such as an SCP, organization policy, or IaC rule so the finding does not recur.

```hcl
# Example: deny public bucket policy at the organization level
resource "aws_s3_bucket_public_access_block" "example" {
  bucket                  = aws_s3_bucket.example.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

### 7. Verify and monitor

Re-scan after remediation, attach evidence, and enable continuous monitoring with alerting. A finding closed without verification is a hope.

### 8. Report for decisions

Summarize posture by account and control family, list the top risks, and state the decisions needed: budget, ownership, or policy exceptions.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Scope | Accounts, regions, and benchmark versions recorded |
| Coverage | Logging sources enabled and complete |
| High-impact checks | Every critical control assessed |
| Validation | High findings confirmed against resource config |
| Prioritization | Ranked by exposure, data, and privilege |
| Remediation | Root cause fixed and preventive control added |
| Verification | Re-scan shows the finding closed |
| Monitoring | Continuous posture alerts enabled |

## Gotchas

- Scanner findings include false positives. Confirm before escalating.
- A public bucket can be blocked by an organization policy and still show in a scan.
- Encryption at rest does not protect data from an over-broad IAM role.
- Root MFA is necessary but not sufficient. Check for root access keys.
- Security groups and NACLs interact; a closed NACL does not fix an open group.
- Cross-account roles with wildcard trust are a common privilege-escalation path.
- IMDSv1 exposure can leak credentials from SSRF. Require IMDSv2.
- Logging enabled after an incident does not provide retrospective evidence.
- Unused access keys are a liability even if they have not leaked.
- A dev account with production data is a production account.
- Fixing findings one by one without preventive controls creates drift.
- Exceptions need an owner, a reason, and an expiry date.

## Output contract

```json
{
  "scope": {"provider": "aws", "accounts": ["prod-1234", "dev-5678"], "benchmark": "CIS AWS 3.0"},
  "summary": {"critical": 2, "high": 7, "medium": 19, "low": 31},
  "top_findings": [
    {
      "id": "CIS-2.1.5",
      "resource": "arn:aws:s3:::example-public",
      "issue": "public bucket with customer PII",
      "priority": "P0",
      "evidence": "s3-public-access-block missing; ACL public-read",
      "remediation": "enable public access block; audit objects; add org policy",
      "owner": "data-platform",
      "due": "2026-12-02"
    }
  ],
  "preventive_controls": ["SCP deny s3:PutBucketAcl public", "IaC policy check in CI"],
  "verification": {"rescan": "2026-12-03", "closed": 6, "open": 2},
  "exceptions": [{"finding": "CIS-3.1", "reason": "legacy app", "expires": "2027-03-01"}]
}
```

## Checklist

- [ ] Accounts, regions, and benchmarks scoped.
- [ ] Native logging and posture tools enabled.
- [ ] High-impact control families checked.
- [ ] High findings validated against resource config.
- [ ] Findings ranked by exposure and data sensitivity.
- [ ] Root cause and preventive control identified.
- [ ] Remediation owned and dated.
- [ ] Re-scan verification completed.
- [ ] Continuous monitoring enabled.
- [ ] Exceptions documented with expiry.

## Related skills

- `cloud-iam-policy-review` for identity and privilege analysis.
- `container-image-hardening` for workload configuration.
- `security-control-mapping` for audit evidence.
- `infrastructure-as-code-drift-detection` for configuration drift.
