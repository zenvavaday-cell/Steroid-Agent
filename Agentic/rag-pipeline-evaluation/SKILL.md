---
name: rag-pipeline-evaluation
description: Evaluates retrieval and answer quality with groundedness, recall, citation, and latency metrics. Use for RAG tuning and release gates.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: agentic
---

# RAG Pipeline Evaluation

## Overview

A RAG system can fail at retrieval, ranking, generation, or citation. End-to-end answer quality hides which stage broke. Evaluate retrieval and generation separately, then evaluate the combined system on the questions users actually ask.

The core metrics are retrieval recall, answer groundedness, answer relevance, citation correctness, and abstention on unanswerable questions.

## When to use

- Tuning chunking, embeddings, or reranking.
- Comparing models or prompts for a knowledge assistant.
- Setting a release gate for a RAG change.
- Investigating hallucinations or missing citations.
- Monitoring a production RAG system over time.

Do not use a single LLM judge score as the only evidence. Combine deterministic checks, human review, and model-based grading.

## Workflow

### 1. Define the task and the golden set

Write the question types, the expected answer style, and the abstention policy. Build a golden set with answerable and unanswerable questions, including multi-hop and ambiguous cases.

```json
{
  "id": "q-014",
  "question": "What is the notice period for a material breach?",
  "type": "single-hop",
  "answerable": true,
  "gold_answer": "30 days",
  "gold_spans": [{"doc": "msa.pdf", "page": 7, "text": "thirty (30) days"}],
  "must_cite": true
}
```

Aim for at least 100 questions, stratified by type and document. Small sets produce unstable estimates.

### 2. Measure retrieval

For each question, retrieve the top-k chunks and compare against the gold spans. Use span overlap, not exact string match.

```python
def recall_at_k(retrieved, gold, k):
    hits = sum(1 for g in gold if any(overlaps(r, g) for r in retrieved[:k]))
    return hits / len(gold)

def mrr(retrieved, gold):
    for rank, chunk in enumerate(retrieved, start=1):
        if any(overlaps(chunk, g) for g in gold):
            return 1 / rank
    return 0.0
```

Report recall@k, MRR, and nDCG. A generation model cannot answer from a chunk that was never retrieved.

### 3. Measure generation groundedness

Split the answer into atomic claims. For each claim, check whether it is supported by the retrieved context.

| Label | Meaning |
| --- | --- |
| Supported | The context entails the claim |
| Contradicted | The context contradicts the claim |
| Not in context | The claim is unsupported |
| Subjective | The claim is opinion or recommendation |

```text
groundedness = supported_claims / total_claims
```

A fluent answer with 60% grounded claims is a hallucination risk, even if it reads well.

### 4. Measure answer relevance and completeness

Compare the answer to the gold answer and the question intent. Use a rubric with anchored levels, not a single 1-10 score.

| Criterion | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Relevance | Off topic | Partially answers | Directly answers |
| Completeness | Misses key facts | Some facts | All required facts |
| Conciseness | Padding or repetition | Some extra | Focused |

### 5. Measure citations

For every citation, verify that the cited span exists, supports the claim, and matches the source. Count citation precision and recall.

```python
citation_precision = supported_citations / total_citations
citation_recall = cited_claims / claims_that_need_citation
```

A citation that points to the right document but the wrong page is still wrong.

### 6. Test abstention

Unanswerable questions should produce an explicit "not enough information" response, not a guess. Measure the false-answer rate and the over-abstention rate.

### 7. Slice the failures

Break results down by question type, document, retrieval rank, and answer length. A global score of 0.82 can hide a 0.40 on multi-hop questions.

### 8. Gate and monitor

Set thresholds before the run: for example recall@10 >= 0.90, groundedness >= 0.95, citation precision >= 0.98, false-answer rate <= 0.02. Block a release that misses a hard gate. Monitor the same metrics on production samples.

## Validation

| Gate | Pass criteria |
| --- | --- |
| Golden set | >= 100 stratified questions with gold spans |
| Retrieval | Recall@k and MRR meet targets |
| Groundedness | Claim support checked, not only fluency |
| Citations | Precision and recall measured |
| Abstention | Unanswerable questions handled correctly |
| Slices | Failures broken down by type and document |
| Reproducibility | Index, model, prompt, and data versions recorded |

## Gotchas

- End-to-end scores hide a retrieval failure. Measure retrieval separately.
- Exact-string matching underestimates recall. Use span overlap or semantic equivalence.
- An LLM judge can prefer fluent answers over correct ones. Calibrate it against human labels.
- A golden set built from the same documents as the index can leak answers. Keep test questions independent.
- Chunk size changes both recall and context length. Tune with the same evaluation set.
- More retrieved chunks can improve recall but distract the generator. Measure both.
- Citation presence is not citation correctness. Verify the span.
- Unanswerable questions are the best test of hallucination and are often missing from the set.
- A model can be grounded but incomplete. Measure both.
- Index staleness makes offline scores better than production. Refresh and re-evaluate.
- Averaging across question types hides the weak slice.
- A single run is noisy. Repeat with multiple seeds and report confidence intervals.

## Output contract

```json
{
  "pipeline": "policy-assistant-v3",
  "golden_set": {"questions": 120, "answerable": 96, "unanswerable": 24},
  "retrieval": {"recall_at_10": 0.91, "mrr": 0.74, "ndcg_at_10": 0.79},
  "generation": {"groundedness": 0.96, "relevance": 0.89, "completeness": 0.84},
  "citations": {"precision": 0.98, "recall": 0.93},
  "abstention": {"false_answer_rate": 0.03, "over_abstention_rate": 0.05},
  "slices": {"multi_hop": {"groundedness": 0.88}, "single_hop": {"groundedness": 0.98}},
  "versions": {"index": "idx-2026-11-30", "model": "gen-v4", "prompt": "rag-12"}
}
```

## Checklist

- [ ] Question types and abstention policy defined.
- [ ] Golden set stratified and independent of the index.
- [ ] Gold spans labeled.
- [ ] Retrieval metrics measured.
- [ ] Groundedness measured at the claim level.
- [ ] Relevance and completeness rubric applied.
- [ ] Citation precision and recall measured.
- [ ] Abstention tested.
- [ ] Results sliced by type and document.
- [ ] Release gates and production monitoring configured.

## Related skills

- `retrieval-augmented-generation-orchestration` for pipeline design.
- `source-grounded-citation-verification` for claim-level citation checks.
- `embedding-index-management` for retrieval index quality.
- `agent-evaluation-harness` for running the evaluation in CI.
