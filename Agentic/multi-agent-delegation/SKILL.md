---
name: multi-agent-delegation
description: Splits work across agents with explicit contracts, handoffs, shared state, and conflict resolution. Use for parallel research, review, and complex builds.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: agentic
---

# Multi-Agent Delegation

## Overview

Delegation is useful when work is parallelizable, specialized, or independent enough to verify separately. It is harmful when agents duplicate effort, edit the same files, or pass vague context. The coordination cost can exceed the work.

A delegation plan defines who does what, what each agent receives, what it must return, how conflicts are resolved, and when the parent stops spending.

## When to use

- Independent research streams that can run in parallel.
- A large codebase change split by non-overlapping directories.
- Specialist review (security, performance, accessibility) alongside implementation.
- Long-running tasks that benefit from a dedicated worker.
- A producer and a verifier that should not share the same context.

Do not delegate work that is small, tightly coupled, or impossible to verify. A single agent is often cheaper and more reliable.

## Workflow

### 1. Decompose by independence, not by role-play

Split on boundaries with clean inputs and outputs: files, services, datasets, or questions. "Researcher" and "writer" can work if the handoff is explicit; "optimist" and "critic" often produce noise.

| Task | Independent? | Delegate? |
| --- | --- | --- |
| Audit 5 services | Yes, one per service | Yes |
| Rename a shared symbol | No, touches same files | No, single writer |
| Draft and review a policy | Sequential handoff | Yes, two stages |
| Brainstorm 20 ideas | Parallel generation | Yes, then dedupe |

### 2. Write a task contract

Every delegated task needs a contract, not a prompt fragment.

```json
{
  "task_id": "audit-auth-service",
  "objective": "Find authentication bypasses in services/auth",
  "inputs": [
    {"path": "services/auth", "commit": "abc123"},
    {"path": "docs/auth-design.md", "sha256": "..."}
  ],
  "output_schema": {
    "findings": [{"severity": "high|medium|low", "file": "string", "line": "integer", "evidence": "string", "fix": "string"}],
    "coverage": "string",
    "open_questions": ["string"]
  },
  "acceptance": ["every finding has a file and line", "no edits outside the report"],
  "budget": {"steps": 30, "minutes": 10, "usd": 2.00},
  "tools": ["read", "grep"],
  "deadline": "2026-12-01T18:00:00Z"
}
```

### 3. Define roles and non-overlap

Name one writer per shared resource. Reviewers read and report; they do not edit the writer's files. If two agents must edit the same file, serialize them or assign disjoint sections.

### 4. Build the handoff protocol

A handoff includes:

- The objective and acceptance criteria.
- The exact artifacts, versions, and hashes.
- What has been tried and rejected.
- Known constraints and forbidden actions.
- The return schema and deadline.

Do not pass the entire parent conversation. Pass the minimum context needed to act, with links to artifacts.

### 5. Manage shared state

Use a single source of truth with version checks. Agents append results to their own namespace; the parent merges. Avoid last-write-wins on shared documents.

```python
def merge_findings(results):
    seen = set()
    merged = []
    for result in results:
        for finding in result["findings"]:
            key = (finding["file"], finding["line"], finding["rule"])
            if key not in seen:
                seen.add(key)
                merged.append(finding)
    return sorted(merged, key=lambda f: f["severity"])
```

### 6. Resolve conflicts

| Conflict | Resolution |
| --- | --- |
| Two agents edit the same file | Serialize, or split by section with a merge owner |
| Contradictory findings | Require evidence and a tie-breaker reviewer |
| Duplicate work | Deduplicate by artifact key before merging |
| One agent stalls | Cancel at deadline and reassign with its partial state |
| Agent exceeds budget | Stop, return partial results, escalate |

### 7. Enforce budgets and cancellation

Every child gets a step, time, and cost budget. The parent tracks the aggregate. A child that exceeds its budget is stopped and reported, not allowed to continue silently.

### 8. Verify before integrating

The parent checks every returned artifact against the contract. Run tests, schema validation, or a second reviewer. A confident child is not evidence.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Contracts | Every task has objective, input, output, acceptance, budget |
| Non-overlap | One writer per shared resource |
| Handoff | Artifacts and versions are explicit |
| Merge | Duplicates and conflicts resolved deterministically |
| Budget | Aggregate spend within the parent budget |
| Verification | Parent validates outputs before integration |
| Audit | Task IDs, agents, and results are recorded |

## Gotchas

- Role-play personas add tokens, not reliability. Delegate concrete work.
- Vague objectives produce broad, unusable reports.
- Two agents editing one file creates lost updates. Serialize writes.
- Passing the full parent context increases cost and leaks irrelevant instructions.
- A child's confidence is not a verification signal.
- Duplicate findings inflate importance. Deduplicate before ranking.
- Children can inherit prompt injections from shared content. Sanitize inputs.
- A stalled child can hold the whole workflow. Set deadlines and cancellation.
- Parallel agents can exhaust a shared rate limit. Budget the aggregate.
- A child with broader tool permissions than needed is a security risk.
- Merging partial results without versions produces inconsistent state.
- More agents do not linearly improve quality. Measure the marginal gain.

## Output contract

```json
{
  "parent_task": "security-review-auth",
  "delegations": [
    {
      "task_id": "audit-auth-service",
      "agent": "security-reviewer",
      "status": "completed",
      "budget_used": {"steps": 18, "usd": 0.84},
      "artifacts": ["reports/auth-findings.json"],
      "accepted": true
    }
  ],
  "merged_findings": 7,
  "conflicts": [],
  "discarded_duplicates": 3,
  "total_cost_usd": 2.10,
  "verification": "parent reran the auth tests and checked each finding"
}
```

## Checklist

- [ ] Work split by independent boundaries.
- [ ] Task contract written for each delegation.
- [ ] One writer per shared resource.
- [ ] Handoff includes artifacts and versions.
- [ ] Shared state has a merge rule.
- [ ] Conflict resolution defined.
- [ ] Step, time, and cost budgets set.
- [ ] Cancellation path tested.
- [ ] Parent verifies outputs before integration.
- [ ] Delegation cost and benefit measured.

## Related skills

- `bounded-multi-tool-orchestration` for the execution loop and budgets.
- `stateful-workflow-checkpointing` for durable handoffs.
- `agent-observability-tracing` for per-agent traces.
- `human-in-the-loop-escalation` for conflicts that need a human.
