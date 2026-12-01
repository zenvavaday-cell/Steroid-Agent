---
name: linux-user-group-administration
description: Manages users, groups, sudo, SSH keys, and access reviews with lockout-safe verification. Use for onboarding, offboarding, and permission audits.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: linux
---

# Linux User and Group Administration

## Overview

Access management is a lifecycle: join, move, leave, and review. Each step needs a clear role model, the minimum privilege, and evidence. Most incidents come from stale accounts, shared credentials, and sudo rules that are broader than the job requires.

Every change must be verifiable from a second session. A hardening or offboarding step that locks out the wrong account is an outage.

## When to use

- Onboarding a new employee or contractor.
- Moving a user between teams.
- Offboarding a departure or a compromised account.
- Auditing sudo, groups, and SSH keys.
- Creating service accounts for automation.
- Preparing evidence for an access review.

Do not use for directory-service design at scale without the identity team. This skill covers the local host and its integration points.

## Workflow

### 1. Inventory the current state

```bash
getent passwd | awk -F: '$3 >= 1000 && $3 < 65534 {print $1, $3, $4, $6, $7}'
getent group | awk -F: '$3 >= 1000 {print $1, $3, $4}'
sudo -l
sudo -l -U <user>
ls -l /etc/sudoers /etc/sudoers.d/
sshd -T | grep -E 'allowusers|allowgroups|passwordauthentication|pubkeyauthentication'
```

Record interactive users, service accounts, groups, sudo rules, SSH keys, and last login. Mark shared accounts and accounts with no owner.

### 2. Define roles before creating accounts

Use groups for access, not individual sudo entries. A simple model:

| Role | Groups | Sudo |
| --- | --- | --- |
| Developer | `dev`, `docker` | Read logs, restart own service |
| Operator | `ops` | Service management, no shell as root |
| DBA | `dba` | Database commands only |
| Break-glass | `wheel` | Full sudo, hardware key, audited |

### 3. Create and modify users

```bash
useradd --create-home --shell /bin/bash --groups dev alice
passwd alice
chage -l alice
usermod --append --groups ops alice
```

Set a temporary password and force a change. Do not reuse UIDs. Check that the home directory and shell exist.

### 4. Scope sudo

Put local rules in `/etc/sudoers.d/` and validate with `visudo -c` before saving.

```ini
# /etc/sudoers.d/ops
%ops ALL=(root) NOPASSWD: /bin/systemctl restart app.service, /bin/systemctl status app.service
Defaults:%ops timestamp_timeout=5
```

Avoid `ALL`, wildcards that allow argument injection, and `NOPASSWD` on shells or editors. A rule for `systemctl` without a fixed unit can be abused.

### 5. Manage SSH keys

```bash
install -d -m 700 -o alice -g alice /home/alice/.ssh
install -m 600 -o alice -g alice /tmp/alice.pub /home/alice/.ssh/authorized_keys
```

Use key options to restrict commands or source addresses where appropriate. Remove keys for departed users and rotate keys on suspicion. Never copy a private key to a server.

### 6. Offboard safely

1. Lock the account: `usermod -L alice`.
2. Expire the password: `chage -E0 alice`.
3. Remove SSH keys and sudo rules.
4. Kill active sessions: `pkill -KILL -u alice`.
5. Reassign or archive home-directory data.
6. Disable the account in the identity provider.
7. Record the evidence.

Do not delete the account immediately if audit or file-ownership requirements need it. Lock first, delete after retention.

### 7. Review access periodically

Quarterly, list every account, group, sudo rule, and key. Confirm the owner and business need. Flag accounts with no login in 90 days, shared accounts, and privilege escalation paths.

```bash
lastlog | awk 'NR==1 || $2=="**Never logged in**"'
grep -R '' /etc/sudoers.d/ 2>/dev/null
```

### 8. Verify without locking yourself out

Keep a root session open. Test a new login from a second terminal. Run `visudo -c` and `sshd -t`. Confirm sudo works for the intended user and fails for an unintended one.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Inventory | Every interactive and service account has an owner |
| Least privilege | Group-based access and scoped sudo |
| SSH | Keys are current, permissions correct, stale keys removed |
| Offboarding | Account locked, sessions killed, keys and sudo removed |
| Review | Access review evidence stored |
| Lockout | Second-session login and sudo tested |
| Audit | Changes logged with ticket and approver |

## Gotchas

- Deleting a user can orphan files and break services. Lock first, reassign data, then delete.
- Reusing a UID can give a new user ownership of old files.
- A sudoers syntax error can break sudo entirely. Always run `visudo -c`.
- `NOPASSWD` on a shell or editor is root access. Scope the command.
- Wildcards in sudo rules can be expanded to inject arguments.
- `authorized_keys` with group or world write permissions may be ignored by sshd.
- `AllowUsers` and `AllowGroups` can lock out a deployment account. Verify the exact name.
- LDAP or SSSD may override local users. Check the effective source with `getent`.
- Killing all user processes can kill a shared service account. Target the human account.
- Password lock does not disable SSH key login. Remove keys and set the shell to `nologin`.
- Shared accounts destroy accountability. Use named accounts with sudo.
- Access reviews that only list accounts miss group membership and SSH keys.

## Output contract

```json
{
  "host": "app-prod-01",
  "action": "offboard",
  "user": "alice",
  "steps": ["locked account", "expired password", "removed 2 keys", "removed sudo rule", "killed 1 session"],
  "data": {"home_archived": "/archive/alice-2026-12-01.tar.zst", "owner_reassigned": "ops"},
  "verification": {"login_blocked": true, "sudo_blocked": true, "root_session_intact": true},
  "evidence": ["ticket OPS-4421", "/var/log/auth.log excerpt"],
  "residual": ["account retained until 2027-03-01 for audit"]
}
```

## Checklist

- [ ] Users, groups, sudo, and keys inventoried.
- [ ] Role model defined.
- [ ] Account created or modified with correct UID and shell.
- [ ] Sudo rules scoped and validated with `visudo -c`.
- [ ] SSH keys installed with correct permissions.
- [ ] Offboarding steps completed.
- [ ] Sessions killed and data reassigned.
- [ ] Access review evidence recorded.
- [ ] Second-session login tested.
- [ ] Changes logged with ticket and approver.

## Related skills

- `linux-security-hardening` for host-level SSH and permission baselines.
- `identity-access-review` for cross-application attestation.
- `linux-systemd-service-management` for service account permissions.
- `dotfiles-manager` for user configuration and secret hygiene.
