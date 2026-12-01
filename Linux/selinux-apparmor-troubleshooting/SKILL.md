---
name: selinux-apparmor-troubleshooting
description: Diagnoses SELinux and AppArmor denials with audit logs, policy modes, and targeted fixes. Use when a service works manually but fails under a confined profile.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: linux
---

# SELinux and AppArmor Troubleshooting

## Overview

Mandatory access control (MAC) denies actions that Unix permissions allow. A service can read a file as root and still be blocked by SELinux or AppArmor because the process domain or profile is not permitted. The fix is a targeted policy or label change, not disabling the framework.

Read the denial, identify the source context and target, and fix the cause. `setenforce 0` is a diagnostic step at most, never a production fix.

## When to use

- A service works when run manually but fails as a systemd unit.
- A file is readable with `cat` but not by the application.
- A port bind or network connection is denied.
- An AppArmor profile blocks a new path or binary.
- A containerized service fails only with SELinux enforcing.

Do not use for ordinary Unix permission errors. Check `namei -l` and ownership first.

## Workflow

### 1. Identify the framework and mode

```bash
getenforce
sestatus
aa-status
cat /sys/kernel/security/lsm
```

SELinux modes are enforcing, permissive, and disabled. AppArmor profiles are enforce or complain. Record the mode before changing anything.

### 2. Reproduce and capture the denial

```bash
# SELinux
sudo ausearch -m AVC,USER_AVC -ts recent
sudo journalctl -k | grep -i -E 'avc|denied'

# AppArmor
sudo journalctl -k | grep -i apparmor
sudo dmesg | grep -i apparmor
```

A SELinux denial looks like:

```text
avc: denied { read } for pid=1234 comm="nginx" name="index.html"
scontext=system_u:system_r:httpd_t:s0
tcontext=unconfined_u:object_r:user_home_t:s0
tclass=file permissive=0
```

Read `scontext` (source domain), `tcontext` (target context), `tclass`, and the denied permission.

### 3. Check labels and profiles

```bash
ls -Z /srv/app /srv/app/index.html
ps -eZ | grep app
matchpathcon /srv/app
```

For AppArmor, inspect the profile:

```bash
aa-status --verbose
cat /etc/apparmor.d/usr.sbin.app
```

### 4. Fix the cause, not the symptom

| Cause | Correct fix |
| --- | --- |
| Wrong file label | `semanage fcontext` + `restorecon` |
| Wrong port label | `semanage port -a -t http_port_t -p tcp 8080` |
| Boolean needed | `setsebool -P httpd_can_network_connect on` |
| Custom policy gap | Generate and review a local policy module |
| AppArmor path missing | Add a rule to the profile and reload |

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/app(/.*)?"
sudo restorecon -Rv /srv/app
```

Avoid `chcon` for permanent changes; it is lost on relabel.

### 5. Generate policy only after review

```bash
sudo ausearch -m AVC -ts recent | audit2allow -M app_local
sudo semodule -i app_local.pp
```

Read the generated rules. A broad `allow` rule can grant more than the service needs. Prefer a targeted type or boolean.

### 6. Handle containers

Containers need the right SELinux label on volumes (`:z` or `:Z`) and may need a custom policy. Do not run privileged containers to avoid a denial.

```bash
docker run -v /srv/data:/data:Z app:latest
```

### 7. Test

```bash
sudo systemctl restart app
sudo ausearch -m AVC -ts recent
sudo aa-logprof   # AppArmor, interactive review
```

Verify the original action succeeds and no new denials appear. Keep the service running for a full request cycle.

### 8. Document and monitor

Record the denial, the fix, the policy module, and the rollback. Alert on new AVC denials. Review custom policy after upgrades.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Denial captured | AVC or AppArmor log with source and target |
| Root cause | Label, boolean, port, or profile gap identified |
| Fix targeted | No blanket permissive mode |
| Verification | Original action succeeds, no new denials |
| Persistence | Fix survives relabel and reboot |
| Rollback | Policy or label change can be reverted |
| Monitoring | New denials alert |

## Gotchas

- `setenforce 0` hides the problem and leaves the host unprotected. Use it only to confirm the cause.
- `chcon` changes are lost on a filesystem relabel. Use `semanage fcontext`.
- Copying files with `cp` can create the wrong context; `cp -Z` or `restorecon` fixes it.
- A denial may be a symptom of a mislabeled parent directory. Check the whole path.
- `audit2allow` output can be overly broad. Review every rule.
- Booleans are safer than custom policy for common cases. Check `getsebool -a`.
- SELinux port labels are separate from firewall rules. A port can be open and still denied.
- AppArmor profiles are path-based. A new binary or symlink can bypass or break the profile.
- Containers may inherit the host policy. Check the volume label and the container runtime policy.
- Audit rate limits can drop denials. Check `auditctl -s`.
- A permissive domain can mask a denial during testing. Check the mode.
- Disabling MAC to fix one service weakens the whole host.

## Output contract

```json
{
  "host": "web-01",
  "framework": "selinux",
  "mode": "enforcing",
  "denial": {
    "source": "httpd_t",
    "target": "user_home_t",
    "class": "file",
    "permission": "read",
    "path": "/srv/app/index.html"
  },
  "root_cause": "content labeled user_home_t",
  "fix": "semanage fcontext -a -t httpd_sys_content_t '/srv/app(/.*)?' && restorecon -Rv /srv/app",
  "persistence": "local fcontext rule",
  "verification": {"service": "running", "new_denials": 0},
  "rollback": "semanage fcontext -d '/srv/app(/.*)?' && restorecon -Rv /srv/app"
}
```

## Checklist

- [ ] Framework and mode identified.
- [ ] Denial reproduced and captured.
- [ ] Source and target contexts read.
- [ ] Labels, booleans, ports, and profiles checked.
- [ ] Root cause identified.
- [ ] Targeted fix applied.
- [ ] Generated policy reviewed for least privilege.
- [ ] Service tested through a full request cycle.
- [ ] Fix persists across relabel and reboot.
- [ ] Monitoring and rollback documented.

## Related skills

- `linux-security-hardening` for host security baselines.
- `linux-systemd-service-management` for service sandboxing.
- `container-image-hardening` for container runtime policy.
- `linux-network-diagnostics` for port and firewall issues.
