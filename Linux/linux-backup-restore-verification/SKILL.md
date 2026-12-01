---
name: linux-backup-restore-verification
description: Designs backups and proves restores with integrity checks, RPO/RTO targets, and retention policies. Use for disaster recovery and data protection reviews.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: linux
---

# Linux Backup and Restore Verification

## Overview

A backup is not a backup until a restore has succeeded. The useful measures are recovery point objective (RPO, how much data you can lose) and recovery time objective (RTO, how long a restore takes). A nightly job that reports success but has never been restored is an assumption, not a control.

Design for the failure modes you expect: disk loss, accidental deletion, ransomware, cloud account compromise, and regional outage. Keep at least one copy offline or immutable.

## When to use

- Designing backups for a server, database, or file share.
- Reviewing whether an existing backup meets RPO/RTO.
- Preparing for ransomware or account-compromise recovery.
- Running a restore drill.
- Auditing retention and legal-hold requirements.

Do not use for a simple file copy on the same disk. That is not a backup.

## Workflow

### 1. Define the data and the objectives

| Dataset | RPO | RTO | Retention | Notes |
| --- | --- | --- | --- | --- |
| Postgres | 15 min | 2 h | 35 days | PITR required |
| App uploads | 24 h | 4 h | 1 year | Object store versioning |
| Config and secrets | 24 h | 1 h | 90 days | Encrypted, access-controlled |

Get the objectives from the business owner. "Best effort" is not an RTO.

### 2. Choose the method

| Method | Use for | Tradeoff |
| --- | --- | --- |
| Filesystem snapshot | Fast local rollback | Same failure domain |
| `restic` or `borg` | Encrypted, deduplicated files | Restore speed |
| Database dump / PITR | Consistent database recovery | Storage and replay time |
| Object-store versioning | Accidental deletion | Cost and lifecycle |
| Immutable offsite copy | Ransomware | Bandwidth and cost |
| Full disk image | Bare-metal recovery | Size and hardware coupling |

Use the 3-2-1 rule: three copies, two media or systems, one offsite or offline.

### 3. Make the backup consistent

A file-level copy of a running database is usually corrupt. Use `pg_dump`, `pg_basebackup`, or a storage snapshot with the database quiesced or in backup mode.

```bash
# Postgres logical backup
pg_dump --format=custom --file=/backup/app-$(date +%F).dump app

# Files with restic
restic backup /srv/app /etc/app --tag daily
```

### 4. Encrypt and protect credentials

Encrypt at rest and in transit. Store the encryption key outside the backup system. A backup repository with the key in the same account is not protected against account compromise.

```bash
restic init --repo s3:s3.example.com/backups/app
restic backup /srv/app --repo s3:s3.example.com/backups/app
```

### 5. Schedule and monitor

Run backups on a schedule with systemd timers or cron. Alert on failure, unexpected size change, and missed runs. Record the snapshot ID, start time, end time, and bytes.

```bash
systemctl list-timers backup-app.timer
journalctl -u backup-app.service -n 50
```

### 6. Restore to an isolated environment

Never restore over production as the first test. Use a separate host, namespace, or account. Restore the latest backup and one older backup to test the retention chain.

```bash
restic restore latest --target /restore/app --repo s3:s3.example.com/backups/app
pg_restore --clean --if-exists --dbname app_restore /restore/app.dump
```

### 7. Verify integrity and application consistency

- Compare checksums for critical files.
- Check row counts and recent timestamps.
- Start the application and run a smoke test.
- Verify permissions, ownership, SELinux contexts, and secrets.
- Confirm the restored data is not older than the RPO.

```bash
sha256sum -c manifest.sha256
psql -d app_restore -c "SELECT count(*) FROM orders;"
```

### 8. Measure and document

Record restore start, finish, and verification time. Compare to RTO. Document the exact commands, dependencies, and gaps. Repeat the drill quarterly or after a major change.

## Validation

| Gate | Pass criteria |
| --- | --- |
| RPO | Latest restore point within the target |
| RTO | Restore plus verification within the target |
| Integrity | Checksums and row counts match |
| Application | Smoke test passes on restored data |
| Security | Encryption keys available and access logged |
| Isolation | Restore did not touch production |
| Retention | Older restore point also succeeds |

## Gotchas

- A snapshot on the same array is not a backup. A lost array loses both.
- A successful backup job does not prove a restorable backup. Restore drills do.
- File-level backups of a live database are often inconsistent. Use native tools.
- Incremental chains break if one increment is missing. Test a full restore, not only the latest file.
- Encryption keys stored with the backups defeat the encryption. Keep them separate.
- Ransomware can encrypt mounted backups. Keep an offline or immutable copy.
- Restoring permissions and SELinux labels is part of the restore. A file with the wrong context can break the service.
- Object-store versioning is not a backup if the bucket policy allows deletion.
- Restore speed depends on network and disk. Measure it, do not assume it.
- A backup that includes secrets may violate policy. Encrypt and restrict access.
- Retention policies interact with legal holds. Confirm before deleting old backups.
- A restore that works on one host may fail on different hardware or kernel. Test the target platform.

## Output contract

```json
{
  "dataset": "app-postgres",
  "rpo_minutes": 15,
  "rto_minutes": 120,
  "backup": {"method": "pg_basebackup + WAL", "schedule": "continuous WAL, daily base", "offsite": true, "immutable": true},
  "restore_drill": {
    "date": "2026-12-01",
    "backup_id": "base-2026-11-30",
    "restore_minutes": 74,
    "verify_minutes": 18,
    "within_rto": true,
    "within_rpo": true
  },
  "checks": {"checksum": "pass", "row_counts": "pass", "smoke_test": "pass", "selinux": "pass"},
  "gaps": ["WAL archive lag alert missing"],
  "next_drill": "2027-03-01"
}
```

## Checklist

- [ ] Data sets and RPO/RTO agreed.
- [ ] Backup method suits the data and failure modes.
- [ ] At least one copy is offsite or immutable.
- [ ] Backups are encrypted and keys are separate.
- [ ] Schedule and failure alerts configured.
- [ ] Restore performed in an isolated environment.
- [ ] Integrity and application checks pass.
- [ ] Restore time measured against RTO.
- [ ] Older retention point tested.
- [ ] Drill documented and scheduled.

## Related skills

- `linux-storage-diagnostics` for disk and filesystem failures.
- `security-incident-response` for ransomware and account compromise.
- `linux-security-hardening` for access control on backup systems.
- `linux-systemd-service-management` for backup timers and services.
