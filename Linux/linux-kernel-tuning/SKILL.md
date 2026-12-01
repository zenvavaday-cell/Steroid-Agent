---
name: linux-kernel-tuning
description: Tunes sysctl, limits, I/O schedulers, and network buffers against measured workloads with rollback. Use for high-throughput servers and latency-sensitive services.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: linux
---

# Linux Kernel Tuning

## Overview

Kernel tuning is applied performance science. Start with a measured bottleneck, change one parameter, and verify the effect under the same workload. Most "optimized" sysctl lists are cargo cult: copied between hosts with different kernels, workloads, and memory.

Persist settings in the right place and keep a rollback. A tuning change that is not reproducible is a superstition.

## When to use

- A service is limited by file descriptors, connections, or socket buffers.
- Network throughput or latency is below the link capacity.
- Disk I/O is bursty or writeback causes latency spikes.
- A database or proxy needs a documented kernel baseline.
- Investigating conntrack table exhaustion or port exhaustion.

Do not tune before profiling. Use `linux-performance-triage` and `linux-network-diagnostics` first.

## Workflow

### 1. Establish a baseline

Record the workload, kernel version, CPU, memory, NIC, disk, and the metric you are trying to improve. Capture p50/p95 latency, throughput, errors, and resource saturation.

```bash
uname -r
sysctl -a > /tmp/sysctl-before.txt
ulimit -a
cat /proc/sys/net/core/somaxconn
```

### 2. Identify the bottleneck

| Symptom | Check |
| --- | --- |
| `EMFILE` or `too many open files` | `ulimit -n`, `/proc/<pid>/limits` |
| Connection refused under load | `somaxconn`, accept queue, backlog |
| Packet drops | `ip -s link`, `nstat -az`, `ss -s` |
| Conntrack full | `sysctl net.netfilter.nf_conntrack_count` |
| Writeback latency | `vmstat`, `iostat`, `/proc/pressure/io` |
| Port exhaustion | `ss -s`, ephemeral range |

### 3. Choose one parameter

| Area | Parameter | Typical change | Risk |
| --- | --- | --- | --- |
| File descriptors | `fs.file-max`, `LimitNOFILE` | Raise for high-connection services | Memory per file |
| Sockets | `net.core.somaxconn` | 4096 or higher | Queue memory |
| Backlog | `net.ipv4.tcp_max_syn_backlog` | 8192 | SYN flood exposure |
| Buffers | `net.core.rmem_max`, `wmem_max` | 16 MB for high BDP | Memory |
| TCP | `net.ipv4.tcp_congestion_control` | `bbr` | Fairness, kernel support |
| Conntrack | `nf_conntrack_max` | Scale to connections | Memory |
| Dirty pages | `vm.dirty_ratio`, `dirty_background_ratio` | Lower for latency | Throughput |
| Swap | `vm.swappiness` | 10 for servers | OOM behavior |
| Huge pages | `vm.nr_hugepages` | Only for databases that need it | Memory reservation |

### 4. Test in staging

Apply the change at runtime first, then run the same benchmark.

```bash
sysctl -w net.core.somaxconn=4096
sysctl -w net.ipv4.tcp_congestion_control=bbr
```

For a service-specific limit, prefer the systemd unit:

```ini
[Service]
LimitNOFILE=65536
```

### 5. Persist the change

```bash
# /etc/sysctl.d/99-app-tuning.conf
net.core.somaxconn = 4096
net.ipv4.tcp_congestion_control = bbr
```

```bash
sysctl --system
```

For limits, use `/etc/security/limits.d/` for login sessions and `LimitNOFILE` in the unit for services. The unit setting is the one that matters for systemd services.

### 6. Verify with A/B runs

Alternate baseline and tuned runs to control drift. Measure the target metric and the guardrail metrics: CPU, memory, error rate, and tail latency.

```bash
for i in 1 2 3; do
  run_benchmark --label baseline
  sysctl -w net.core.somaxconn=4096
  run_benchmark --label tuned
  sysctl -w net.core.somaxconn=128
done
```

### 7. Roll back

Keep the before snapshot and a documented rollback command. If the change does not improve the target or hurts a guardrail, revert it.

```bash
sysctl -p /etc/sysctl.d/99-app-tuning.conf
# or remove the file and reload
rm /etc/sysctl.d/99-app-tuning.conf && sysctl --system
```

### 8. Document

Record the kernel version, workload, parameter, old value, new value, evidence, and rollback. Re-test after a kernel upgrade.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Baseline | Before values and workload recorded |
| Attribution | One parameter changed and measured |
| Improvement | Target metric improves beyond noise |
| Guardrails | CPU, memory, errors, and tail latency stable |
| Persistence | Setting survives reboot and service restart |
| Rollback | Revert command tested |
| Documentation | Kernel version and evidence stored |

## Gotchas

- Copying a sysctl list from the internet can hurt a different workload.
- `ulimit -n` in a shell does not change a systemd service. Set `LimitNOFILE` in the unit.
- Raising `somaxconn` without raising the application backlog has no effect.
- Large socket buffers increase memory per connection. Budget for concurrency.
- `tcp_tw_reuse` can break NAT and is not a universal fix.
- Disabling conntrack can break NAT, firewalls, and Kubernetes.
- Lowering `vm.swappiness` does not disable swap. Use `swapoff` only with enough memory.
- Huge pages reserve memory at boot. Overallocating causes OOM.
- Dirty page ratios that are too low reduce write throughput; too high increase latency.
- I/O scheduler names and availability differ by kernel and device type.
- Kernel upgrades can change defaults and invalidate tuning.
- A tuning change that improves a benchmark can worsen tail latency under real traffic.
- `sysctl --system` loads files in lexical order. Later files override earlier ones.

## Output contract

```json
{
  "host": "edge-proxy-03",
  "kernel": "6.12.4",
  "workload": "TLS proxy, 40k concurrent connections",
  "baseline": {"p95_ms": 42, "rps": 18000, "errors": 0.002},
  "change": {"parameter": "net.core.somaxconn", "from": 128, "to": 4096},
  "after": {"p95_ms": 31, "rps": 24500, "errors": 0.001},
  "persistence": "/etc/sysctl.d/99-proxy-tuning.conf",
  "rollback": "remove file and run sysctl --system",
  "guardrails": {"cpu_pct": 61, "memory_pct": 48},
  "verified": true
}
```

## Checklist

- [ ] Workload and baseline recorded.
- [ ] Bottleneck identified with evidence.
- [ ] One parameter selected.
- [ ] Change tested at runtime in staging.
- [ ] Guardrail metrics checked.
- [ ] Setting persisted correctly.
- [ ] Service-level limit set in the unit, not only the shell.
- [ ] A/B verification completed.
- [ ] Rollback tested.
- [ ] Documentation updated for the kernel version.

## Related skills

- `linux-performance-triage` for finding the bottleneck.
- `linux-network-diagnostics` for packet loss and connection issues.
- `linux-storage-diagnostics` for I/O latency.
- `linux-systemd-service-management` for service limits and persistence.
