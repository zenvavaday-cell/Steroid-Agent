---
name: memory-leak-investigation
description: Diagnoses leaks with heap snapshots, allocation trends, retention paths, and production-safe capture. Use for rising RSS, OOM kills, and long-lived services.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: engineering
---

# Memory Leak Investigation

## Overview

A memory leak is memory that remains reachable but is no longer useful, so the collector cannot reclaim it. Rising RSS is not proof of a leak: caches, fragmentation, lazy collection, and native allocations all look similar. The investigation separates live heap, allocation rate, native memory, and retained objects.

Capture evidence over time under steady load. A single snapshot shows what is held; a diff shows what is growing.

## When to use

- RSS or container memory climbs steadily under constant traffic.
- The process is OOM-killed after hours or days.
- GC time or frequency increases without a traffic increase.
- A long-lived worker slows down over time.
- A heap dump shows a growing retained set.

Do not use for a sudden one-time spike after a deploy. Use `application-performance-profiling` and `container-log-diagnostics` first.

## Workflow

### 1. Confirm the pattern

Run a steady-load soak test or observe production for at least one full cycle. Plot memory against time and traffic.

| Pattern | Likely cause |
| --- | --- |
| Sawtooth returns to baseline | Normal GC, not a leak |
| Monotonic growth after GC | Suspect leak |
| Step increase after deploy | New allocation or cache |
| Growth only under specific requests | Per-request retention |
| Native memory grows, heap flat | Off-heap or native leak |

### 2. Establish a baseline

Record the runtime version, heap flags, container limit, load profile, and GC settings. Capture memory at startup, after warmup, and at fixed intervals.

```bash
# Container
docker stats --no-stream <container>
cat /sys/fs/cgroup/memory.current

# JVM
jcmd <pid> GC.heap_info
jcmd <pid> VM.flags

# Go
curl -s localhost:6060/debug/pprof/heap > heap.pprof

# Python
python -c "import tracemalloc; tracemalloc.start()"
```

### 3. Capture comparable snapshots

Take snapshots at the same point in the workload, not at arbitrary times. For a diff, force a GC first if the runtime allows it.

```bash
# JVM: class histogram and heap dump
jcmd <pid> GC.class_histogram > hist-1.txt
jcmd <pid> GC.heap_dump /tmp/heap-1.hprof

# Node.js: heap snapshot via inspector or signal
kill -USR2 <pid>   # if configured
node --heapsnapshot-signal=SIGUSR2 app.js
```

### 4. Diff retained sets

Sort by retained size, not shallow size. In Eclipse MAT, use the leak suspects report and dominator tree. In Chrome DevTools, compare snapshots and filter by "objects allocated between snapshot 1 and 2".

Look for:

- Collections that only grow.
- Caches without eviction or TTL.
- Event listeners or subscribers never removed.
- Thread-local maps keyed by request or tenant.
- Classloader or module references that pin old versions.
- Closures capturing large objects.
- Connection or statement pools that grow without bound.

### 5. Check native and off-heap memory

If heap is stable but RSS grows, inspect:

```bash
pmap -x <pid> | sort -k3 -n | tail
jcmd <pid> VM.native_memory summary   # if NMT enabled
valgrind --leak-check=full ./app      # development only
```

Common causes: direct byte buffers, memory-mapped files, native libraries, thread stacks, and allocator fragmentation.

### 6. Make capture production-safe

A heap dump pauses the process and can be as large as the heap. Check free disk, schedule during low traffic, and use a canary instance when possible. Never dump a heap containing unencrypted secrets to a shared bucket.

### 7. Fix the retention

Prefer a bounded structure with eviction over a manual cleanup. For listeners, pair every subscribe with an unsubscribe in a lifecycle hook. For caches, set maximum size, TTL, and a metrics counter.

```python
from cachetools import TTLCache

cache = TTLCache(maxsize=10_000, ttl=300)

def lookup(key):
    if key in cache:
        return cache[key]
    value = load(key)
    cache[key] = value
    return value
```

### 8. Verify with a soak test

Run the same load for at least twice the original failure window. Confirm that memory after GC returns to a stable band and that the growth rate is near zero.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Leak confirmed | Post-GC memory grows across multiple cycles |
| Growth attributed | Dominator or diff points to a specific retained set |
| Fix bounded | Cache or collection has a hard limit |
| Soak test | Memory stable for 2x the original failure window |
| No regression | Latency, throughput, and GC pause within baseline |
| Production guard | Memory alert with a rate-of-change threshold |

## Gotchas

- A large heap is not a leak. Check whether it is bounded and whether GC reclaims it.
- Forcing a full GC can hide a leak by making the baseline look clean.
- Heap dumps pause the process and can trigger the OOM you are trying to avoid.
- Shallow size misleads. Use retained size and dominator paths.
- Caches are the most common "leak" and the easiest to bound.
- ThreadLocal values live as long as the thread. Pooled threads never release them without cleanup.
- Classloader leaks keep entire applications alive after redeploy.
- Native buffers and memory-mapped files do not appear in heap dumps.
- Container limits count page cache and child processes. Check the cgroup, not only the process.
- A leak can be masked by a restart policy. Count restarts before declaring stability.
- Profiling tools can allocate memory themselves. Measure with the tool off after diagnosis.
- A fix without a soak test is a hypothesis.

## Output contract

```json
{
  "service": "search-api",
  "runtime": "JVM 21",
  "symptom": "RSS grows 80 MB/hour under 200 rps, OOM after 9 hours",
  "pattern": "post-GC growth",
  "suspect": "unbounded tenant cache in QueryPlanner",
  "evidence": ["heap-1.hprof", "heap-2.hprof", "hist-diff.txt"],
  "fix": "bounded Caffeine cache, max 50k entries, 10-minute TTL",
  "soak": {"duration_hours": 24, "growth_mb_per_hour": 0.3, "gc_pause_p95_ms": 42},
  "guard": "alert if post-GC heap grows > 5% over 1 hour",
  "status": "resolved"
}
```

## Checklist

- [ ] Growth pattern confirmed across GC cycles.
- [ ] Baseline and load profile recorded.
- [ ] Comparable snapshots captured.
- [ ] Retained-set diff analyzed.
- [ ] Native and off-heap memory checked.
- [ ] Capture performed safely with disk and pause controls.
- [ ] Root retention path identified.
- [ ] Fix uses a bounded structure or lifecycle cleanup.
- [ ] Soak test covers at least 2x the failure window.
- [ ] Memory alert and restart-count monitor added.

## Related skills

- `application-performance-profiling` for CPU and latency hotspots.
- `container-log-diagnostics` for OOMKilled and cgroup limits.
- `linux-performance-triage` for host-level memory pressure.
- `distributed-trace-analysis` for per-request allocation patterns.
