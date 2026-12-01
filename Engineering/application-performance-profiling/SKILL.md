---
name: application-performance-profiling
description: Profiles CPU, memory, lock, and I/O hotspots, then verifies optimizations with repeatable benchmarks. Use for slow endpoints, jobs, and services.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: engineering
---

# Application Performance Profiling

## Overview

Performance work fails when it starts with a guess. A profiler shows where time and memory actually go; a benchmark shows whether a change helped. The discipline is: define the regression, reproduce it, profile the hot path, change one variable, and re-measure under the same conditions.

A flame graph is evidence, not a diagnosis. The widest frame may be a symptom of a slow dependency, lock contention, or garbage collection.

## When to use

- An endpoint, job, or CLI is slower than its SLO.
- CPU or memory usage rose after a release.
- Throughput plateaus before the expected capacity.
- A benchmark claims an improvement but production does not show it.
- Preparing a performance regression test for CI.

Do not use for a one-off slow query without checking the database plan first. Use `database-query-optimization` for that.

## Workflow

### 1. Define the regression precisely

Record the operation, input size, environment, baseline value, target value, and measurement window. Use a metric that matters: p95 latency, throughput at fixed concurrency, CPU seconds per request, or allocations per operation.

```text
operation: POST /v1/search
baseline: p95 840 ms, 120 req/s at 20 workers
target:   p95 <= 300 ms, 300 req/s at 20 workers
```

### 2. Build a reproducible benchmark

Use a production-like dataset, warm up the JIT or caches, run multiple trials, and report the distribution. Pin CPU frequency and isolate noisy neighbors where possible.

```bash
hyperfine --warmup 5 --runs 20 './bench.sh'
wrk -t4 -c40 -d60s --latency http://localhost:8080/v1/search
```

For a function-level benchmark, use the language's harness (`pytest-benchmark`, `criterion`, `go test -bench`, JMH) and compare against a baseline commit.

### 3. Profile CPU

| Runtime | Command | Output |
| --- | --- | --- |
| Native / Go | `perf record -F 99 -g -- ./app` | `perf report`, flame graph |
| Go | `go tool pprof -http=:0 cpu.pprof` | Flame graph, top |
| Python | `py-spy record -o profile.svg --pid <pid>` | Flame graph |
| JVM | `async-profiler -e cpu -d 30 -f cpu.html <pid>` | Flame graph |
| Node.js | `node --cpu-prof app.js` | `.cpuprofile` |
| .NET | `dotnet-trace collect --profile cpu-sampling` | Speedscope |

Read self time before cumulative time. A wide frame with low self time is waiting on children.

### 4. Profile memory and allocation

```bash
# Python
python -m tracemalloc -X tracemalloc=10 app.py

# Go
go tool pprof -http=:0 mem.pprof

# JVM
jcmd <pid> GC.heap_info
jcmd <pid> JFR.start duration=60s filename=recording.jfr

# Node.js
node --inspect app.js   # capture a heap snapshot in Chrome DevTools
```

Distinguish live heap, allocation rate, and native memory. A high allocation rate can cause GC latency without a large live set.

### 5. Check locks and I/O

- Look for blocked threads, long monitor waits, and contention in the profiler.
- Compare CPU time to wall time. A high wall-to-CPU ratio suggests waiting.
- Check disk and network latency with `iostat`, `strace -c`, or distributed traces.
- For async runtimes, inspect event-loop lag and blocking calls.

### 6. Form one hypothesis at a time

Write the hypothesis, the expected effect, and the measurement. Change one variable. If you change the cache, the query, and the thread pool together, you cannot attribute the result.

### 7. Verify with the same benchmark

Run the baseline and the candidate in the same session, alternating trials to control drift. Report the median and a confidence interval, not a single run.

```python
import statistics

def compare(baseline, candidate):
    return {
        "baseline_median": statistics.median(baseline),
        "candidate_median": statistics.median(candidate),
        "change_pct": (statistics.median(candidate) / statistics.median(baseline) - 1) * 100,
    }
```

### 8. Guard the improvement

Add a benchmark or load test to CI with a generous threshold, or a production SLO alert. A performance fix without a guard regresses quietly.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Reproducible | Same result across at least 5 trials |
| Baseline | Captured on the same hardware and dataset |
| Attribution | Profile points to the changed code path |
| Improvement | Target metric improves beyond noise |
| No regression | Throughput, error rate, and memory are not worse |
| Guard | Benchmark or alert prevents recurrence |

## Gotchas

- A profiler changes timing. Use sampling for production and confirm with a separate measurement.
- Warmup matters for JIT, connection pools, and caches. Exclude it from the measurement.
- Microbenchmarks often optimize away the work. Use realistic inputs and consume the result.
- p50 can improve while p99 worsens. Always inspect the tail.
- CPU frequency scaling and noisy neighbors create false regressions.
- Optimizing a cold path does not move the user-facing metric.
- GC pauses appear as application latency. Check GC logs before blaming the code.
- Lock contention can look like CPU burn in a profile. Inspect thread states.
- Caching shifts cost to invalidation and memory. Measure both.
- Distributed systems move the bottleneck. Re-profile after every change.
- A benchmark that runs for 10 seconds measures startup, not steady state.
- Production traffic mixes differ from synthetic load. Validate with real traces.

## Output contract

```json
{
  "operation": "POST /v1/search",
  "environment": "staging, 4 vCPU, dataset 1M docs",
  "baseline": {"p50_ms": 210, "p95_ms": 840, "throughput_rps": 120},
  "candidate": {"p50_ms": 95, "p95_ms": 280, "throughput_rps": 310},
  "change": "-66.7% p95, +158% throughput",
  "hotspot": "JSON deserialization in response builder",
  "evidence": ["profile/search-before.svg", "profile/search-after.svg"],
  "guard": "bench/search_bench.py in CI, threshold 350 ms p95",
  "risks": ["cache memory increased 180 MB"]
}
```

## Checklist

- [ ] Regression and target metric defined.
- [ ] Benchmark uses production-like data and concurrency.
- [ ] Warmup and multiple trials included.
- [ ] CPU profile captured and interpreted.
- [ ] Memory and allocation behavior checked.
- [ ] Lock and I/O waits checked.
- [ ] One variable changed per experiment.
- [ ] Improvement verified with the same benchmark.
- [ ] Tail latency and resource use checked.
- [ ] Regression guard added.

## Related skills

- `database-query-optimization` for slow queries and plans.
- `memory-leak-investigation` for growing memory rather than slow CPU.
- `distributed-trace-analysis` for latency across services.
- `test-driven-verification-loop` for a benchmark-backed change loop.
