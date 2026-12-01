---
name: build-cache-optimization
description: Finds cache misses and invalidations, then tunes the build graph, keys, and remote cache. Use for slow CI builds and developer feedback loops.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: engineering
---

# Build Cache Optimization

## Overview

Build caching is a correctness problem disguised as a speed problem. A cache hit is only safe when the key captures every input that can change the output. A fast build that reuses a stale artifact is worse than a slow correct one.

Optimize in this order: make steps cacheable, make inputs hermetic, fix key invalidation, add a remote cache, then parallelize. Most "cache misses" are non-determinism, not a missing cache.

## When to use

- CI builds are slow and developers wait on feedback.
- Cache hit rate is low or drops after a change.
- A build produces different artifacts on different machines.
- A monorepo rebuilds everything for a one-line change.
- Introducing a remote cache or build system.

Do not use when the build is already under the target and stable. Measure first.

## Workflow

### 1. Measure the baseline

Record total build time, per-target time, cache hit rate, and artifact size. Separate cold, warm-local, and warm-remote builds.

```bash
# Bazel
bazel build //... --profile=profile.json
bazel analyze-profile profile.json

# Turborepo
turbo run build --dry=json > turbo-graph.json

# Gradle
./gradlew build --scan
```

### 2. Identify cacheable units

A step is cacheable when its outputs depend only on declared inputs. Common units: compiler actions, test runs, lint, codegen, and container layers.

Mark steps that are inherently non-cacheable: deploy, publish, signing, and anything that reads a secret or the current time.

### 3. Audit cache keys

A correct key includes:

| Input | Example |
| --- | --- |
| Source files | Content hash, not mtime |
| Dependencies | Lockfile hash and transitive graph |
| Toolchain | Compiler version, flags, target triple |
| Environment | Only variables that affect output |
| Generated code | Upstream action digest |
| Build config | Optimization level, features |

A key that includes the absolute workspace path or a timestamp will miss on every machine.

### 4. Remove non-determinism

```bash
# Find timestamps and absolute paths in outputs
rg -n '/home/|/workspace/|20[0-9]{2}-[0-9]{2}-[0-9]{2}' dist/

# Compare two clean builds
tar -cf first.tar dist && ./build.sh && tar -cf second.tar dist
cmp <(tar -xOf first.tar ./dist/app.js) <(tar -xOf second.tar ./dist/app.js)
```

Set `SOURCE_DATE_EPOCH`, sort generated files, normalize paths, and pin tool versions. Exclude build IDs that change per run unless the output needs them.

### 5. Add a remote cache

Configure read and write access, compression, retention, and eviction. Use authentication and encryption. Do not let untrusted pull requests write to a cache that trusted builds read.

```yaml
# GitHub Actions cache example
- uses: actions/cache@v4
  with:
    path: |
      ~/.cache/go-build
      ~/.cache/pip
    key: ${{ runner.os }}-${{ hashFiles('**/go.sum', '**/requirements.txt') }}
    restore-keys: |
      ${{ runner.os }}-
```

For Bazel, use a remote cache with `--remote_cache` and a content-addressed key. For Docker, use BuildKit `--cache-to type=registry`.

### 6. Improve the build graph

- Split large targets into smaller cacheable actions.
- Remove unnecessary dependencies from the graph.
- Parallelize independent targets.
- Shard tests by timing data.
- Avoid rebuilding a package when only its tests changed.

### 7. Verify

Run a cold build, a warm-local build, and a warm-remote build on a clean machine. Compare outputs byte-for-byte where possible. Track hit rate and p50/p95 build time over a week.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Determinism | Two clean builds produce identical artifacts |
| Hit rate | Warm cache hit rate above the target, for example 80% |
| Correctness | Cached and uncached outputs are identical |
| Isolation | Untrusted builds cannot poison the trusted cache |
| Speed | p50 and p95 build times improve |
| Retention | Cache size and eviction stay within budget |

## Gotchas

- A cache key with a timestamp or absolute path never hits across machines.
- Including a secret in a cache key leaks it to logs and remote storage.
- Caching a test that reads the current time or network produces false passes.
- Cache poisoning is a supply-chain attack. Separate trust domains and sign artifacts.
- A high hit rate can hide a wrong key. Compare outputs, not only counts.
- Compressing huge artifacts costs more CPU than it saves in transfer.
- Remote cache latency can dominate for small actions. Measure end-to-end.
- Eviction policy can remove the hot artifacts first. Size the cache for the working set.
- Test caching can hide flaky tests. Rerun uncached on a schedule.
- Docker layer caching is invalidated by any earlier layer change. Order layers by change frequency.
- Parallel builds can expose undeclared dependencies. Run with a clean graph occasionally.
- A faster build that skips required codegen is a correctness bug.

## Output contract

```json
{
  "build": "monorepo-web",
  "baseline": {"cold_s": 920, "warm_local_s": 410, "hit_rate": 0.42},
  "candidate": {"cold_s": 880, "warm_local_s": 95, "hit_rate": 0.86},
  "changes": [
    "content-hash cache keys",
    "removed absolute path from generated source",
    "remote cache for compiler actions",
    "test sharding by historical timing"
  ],
  "verification": {"deterministic": true, "cached_equals_uncached": true, "poisoning_control": "read-only for forks"},
  "risks": ["remote cache outage falls back to cold build"]
}
```

## Checklist

- [ ] Baseline cold, warm-local, and warm-remote times recorded.
- [ ] Cacheable and non-cacheable steps classified.
- [ ] Cache keys include all relevant inputs.
- [ ] Non-determinism removed and verified.
- [ ] Remote cache authenticated, encrypted, and trust-separated.
- [ ] Build graph split and parallelized.
- [ ] Cached and uncached outputs compared.
- [ ] Hit rate and latency monitored.
- [ ] Eviction and retention sized.
- [ ] Cache poisoning controls tested.

## Related skills

- `monorepo-dependency-graphing` for affected-target selection.
- `ci-cd-failure-diagnosis` for build failures after cache changes.
- `flaky-test-detection` for tests that caching can mask.
- `container-image-hardening` for Docker layer and registry cache controls.
