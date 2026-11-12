# Performance and Benchmarks

All numbers below are real measurements with a documented methodology, not projected or assumed. Full detail and raw output: [`docs/operations/production-readiness.md`](../blob/main/docs/operations/production-readiness.md), [`docs/architecture/data-platform/data-at-scale.md`](../blob/main/docs/architecture/data-platform/data-at-scale.md), [`docs/operations/capacity-planning.md`](../blob/main/docs/operations/capacity-planning.md).

| Metric | Result |
|---|---|
| Matching API, single-request latency | ~0.3s |
| Matching API, p95 @ 20 concurrent requests | 0.57s (was 1.84s before fixing a single-worker-process bottleneck) |
| Matching API, throughput | 56.1 req/s at 4 uvicorn workers (up from 14.2 req/s at 1 worker) |
| Matching API, 6-minute soak test | Stable p50 ~0.17–0.18s, no degradation over the run |
| Synthetic scale test | 1,000,000 candidates / 50,000 jobs generated and exercised end to end (Postgres bulk-load ~11m40s, Neo4j graph sync ~15m50s) |
| Matching quality (NDCG@10) | Rule-based baseline 0.645 → embeddings-blended 0.878 (now the default ranking path) |
| Skill extraction quality (F1) | Baseline 0.504 (untuned) → 0.60–0.68 across tuned runs (model switched to `qwen2.5:1.5b`); most recent re-run on updated synthetic data: 0.6766 |
| LLM/embedding path under concurrency | Throughput **0.28 → 0.16 req/s** and p95 latency **~18s → ~58s** as concurrent requests rose from 3 to 6 against the single Ollama instance — see [Security and Operations](Security-and-Operations) |

<details>
<summary>Why the skill-extraction F1 is a range, not one number</summary>

Skill-extraction quality is reported across a range (0.60–0.68) rather than a single figure because the LLM is not run at temperature 0 — repeated evaluation runs on the same golden dataset produce slightly different F1 scores from normal generation variance. This is reported as a range deliberately, not rounded to a single reassuring number.

</details>

## How quality is measured

A dedicated evaluation harness (`app/evaluation/`) defines ground truth independently from the scoring formula under test — ranking quality is measured against occupation-alignment ground truth, not against the same blended formula being evaluated, specifically to avoid circular evaluation. Results (Precision@K, Recall@K, NDCG@K, MRR) are logged to MLflow for run-level comparison and to Postgres for per-candidate drill-down. See [ai-ml-and-mlops.md](../blob/main/docs/architecture/ai-ml-and-mlops.md).

Back to **[Home](Home)** · **[Architecture](Architecture)**.
