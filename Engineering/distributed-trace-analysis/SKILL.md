---
name: distributed-trace-analysis
description: Reconstructs request paths from traces, finds latency outliers, and attributes delay to services and spans. Use for microservice latency and error investigations.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: engineering
---

# Distributed Trace Analysis

## Overview

A trace is a tree of spans for one request. It shows where time was spent, which service called which, and where an error originated. The useful question is not "which service is slow" but "which span adds the latency, and is that time self-time, queue time, or a child call?"

Analyze the critical path, not every span. A request with 200 spans usually has one or two that explain the tail.

## When to use

- p95 or p99 latency is above SLO and logs do not show why.
- A request crosses several services and the slow hop is unclear.
- Error rates rise in one dependency.
- A retry, queue, or async boundary is suspected.
- Validating a performance fix across services.

Do not use for a single-process CPU profile. Use `application-performance-profiling` first.

## Workflow

### 1. Define the trace query

Filter by service, operation, status, duration, and time window. Compare a slow cohort with a fast cohort from the same period.

```text
service.name = "checkout-api"
operation = "POST /v1/checkout"
duration > 2s
status = error or ok
window = last 60 minutes
```

### 2. Check the aggregate before the individual trace

Look at span metrics grouped by service and operation:

```promql
histogram_quantile(0.95,
  sum by (service_name, span_name) (
    rate(traces_spanmetrics_latency_bucket[5m])
  )
)
```

This tells you which operation owns the tail. Then open individual traces to see why.

### 3. Reconstruct the critical path

For each span, compute:

```text
self_time = duration - sum(child_durations)
critical_path = child with the largest duration at each level
```

A span with high duration and low self-time is waiting on a child. A span with high self-time is doing work locally: CPU, locks, serialization, or a non-instrumented dependency.

### 4. Attribute the delay

| Symptom | Likely cause | Evidence |
| --- | --- | --- |
| Parent long, child long, deep chain | Downstream dependency | Critical path ends in one service |
| Parent long, children short | Local CPU or lock | High self-time, CPU profile |
| Gap between spans | Queue, network, or async wait | Timestamps and logs |
| Many parallel children | Fan-out saturation | Worker pool or connection limit |
| Repeated child calls | N+1 or retry storm | Count and status per child |
| Error span early | Upstream dependency failure | Status, error message, retries |

### 5. Check clock skew and async gaps

Span timestamps come from different hosts. A child that appears to start before its parent may be clock skew, not a bug.

- Compare host clocks with NTP.
- Use span links or messaging context for async work.
- Check queue publish and consume timestamps.
- Include retry attempts as child spans or attributes.

### 6. Correlate with logs and metrics

Use the trace ID as the join key. Pull logs for the slow span and compare pod CPU, memory, connection pool, and error rate at the same minute. A trace shows the path; metrics show the resource.

### 7. Reproduce and verify

If the trace points to a specific dependency, reproduce with a synthetic request and the same headers. After a fix, compare the same percentile and the same traffic mix.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Trace coverage | Slow requests have complete spans across services |
| Attribution | One span or dependency explains the tail |
| Clock check | Skew ruled out or corrected |
| Correlation | Logs and metrics agree with the trace |
| Fix verified | p95/p99 returns to target on the same query |
| Regression guard | SLO alert or trace-based test added |

## Gotchas

- Sampling hides rare slow traces. Check tail-based sampling and error-biased sampling.
- Incomplete instrumentation makes a local problem look like a downstream one.
- Clock skew creates negative or overlapping spans. Do not infer causality from timestamps alone.
- Async work often loses trace context. Propagate context through message headers.
- Retries multiply spans and can make a dependency look healthier than it is.
- A long queue wait may appear as a gap between spans, not as a span.
- Fan-out can saturate a shared pool that is invisible in the trace.
- p95 can hide a p99 problem. Check several percentiles and the maximum.
- Trace IDs are not user IDs. Avoid putting PII in span attributes.
- A slow trace from a debug build may not represent production.
- Service maps built only from traces miss uninstrumented dependencies.
- Fixing the slowest span can move the bottleneck to the next one. Re-measure.

## Output contract

```json
{
  "query": "service=checkout-api operation=POST /v1/checkout duration>2s",
  "window": "2026-12-01T09:00:00Z/2026-12-01T10:00:00Z",
  "p95_ms": 1840,
  "critical_path": [
    {"service": "checkout-api", "span": "POST /v1/checkout", "self_ms": 40},
    {"service": "inventory-api", "span": "reserve", "self_ms": 1180},
    {"service": "postgres", "span": "SELECT ... FOR UPDATE", "self_ms": 940}
  ],
  "cause": "row lock contention on inventory table",
  "evidence": ["trace/abc123", "metric/inventory_lock_wait"],
  "fix": "shorten transaction and add partial index",
  "verification": {"p95_ms_after": 310, "error_rate_after": 0.001}
}
```

## Checklist

- [ ] Query scope and time window defined.
- [ ] Aggregate span metrics reviewed.
- [ ] Slow and fast cohorts compared.
- [ ] Critical path reconstructed.
- [ ] Self-time versus child-time separated.
- [ ] Clock skew and async gaps checked.
- [ ] Logs and metrics correlated by trace ID.
- [ ] Root cause attributed to a span or dependency.
- [ ] Fix verified against the same query.
- [ ] Sampling and instrumentation gaps documented.

## Related skills

- `application-performance-profiling` for local CPU and lock hotspots.
- `agent-observability-tracing` for agent-specific spans and token accounting.
- `container-log-diagnostics` for pod-level resource limits.
- `incident-postmortem-generation` for turning the finding into follow-up actions.
