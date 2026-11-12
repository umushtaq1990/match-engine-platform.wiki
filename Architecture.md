# Architecture

Two C4-style diagrams anchor the design, generated directly from the running system — see [`docs/architect/`](../tree/main/docs/architect) for the editable `.drawio` sources and rendered PNGs (Solution Context and full Technical Architecture).

## The pattern

JME is built as a **shared data and AI/ML foundation** (a relational + vector + graph data platform, a shared LLM/embedding serving layer, a shared evaluation harness) supporting a **set of reusable recommendation and intelligence services** (retrieval, scoring, explanation, skill-gap/coverage analysis), exposed through **standardized application interfaces** (versioned REST APIs behind a gateway, a thin demo UI) to the specific business capabilities this repo implements — candidate↔job matching, skill extraction, and course recommendations.

```mermaid
flowchart TB
    subgraph BIZ["Business capabilities"]
        B1["Candidate <-> Job matching"]
        B2["Skill-gap analysis"]
        B3["Course recommendations"]
    end
    subgraph SVC["Reusable intelligence services"]
        S1["Retrieve-then-score ranking"]
        S2["LLM-based extraction & canonicalization"]
        S3["Explanation & skill-gap engine"]
        S4["Evaluation harness (Precision/Recall/NDCG/MRR)"]
    end
    subgraph PLAT["Shared data & AI/ML platform"]
        P1["Relational + vector store (Postgres/pgvector)"]
        P2["Knowledge graph (Neo4j/GDS)"]
        P3["LLM + embedding serving (Ollama)"]
        P4["Experiment tracking (MLflow)"]
    end
    BIZ --> SVC --> PLAT
```

A business capability is an application built on reusable services, which are themselves built on a shared platform — not a single monolithic matching script. This pattern's applicability beyond talent intelligence (internal workforce mobility, product/customer recommendations, other retrieve-then-rank problems) is discussed but **not implemented** — see [`README.md` §11](../blob/main/README.md#11-extensibility-and-potential-future-applications).

## Request flow

A candidate request for job matches travels: **Load Balancer → Reverse Proxy → API Gateway → matching API → {Postgres, Redis, Ollama embeddings}**, with a behavioral event published asynchronously via Redis Streams to the analytics service so the response path never blocks on it. A skill-extraction request follows the same ingress chain to the extraction service, which calls Ollama synchronously for LLM generation and per-phrase embedding canonicalization.

## Layers

Each layer is a Level-3 (C4 Component) view with its own doc and its own diagram cropped from the master Technical Architecture diagram — full detail: [`docs/README.md`](../blob/main/docs/README.md#architecture-layers-docsarchitecture).

| Layer | Summary | Doc |
|---|---|---|
| Ingress & identity | Real nginx Load Balancer, 2× Reverse Proxy replicas, API Gateway, plus Keycloak OIDC SSO — not a diagram placeholder | [ingress-and-identity.md](../blob/main/docs/architecture/ingress-and-identity.md) |
| Frontend | Streamlit demo UI (candidate upload-CV/view-matches, employer view-matches) | [frontend.md](../blob/main/docs/architecture/frontend.md) |
| Matching engine | Scoring formula, eligibility rules, skill-gap logic | [matching-engine.md](../blob/main/docs/architecture/application-services/matching-engine.md) |
| Behavioral analytics | Event ingestion, Redis Streams consumer, RFM segmentation | [behavioral-analytics.md](../blob/main/docs/architecture/application-services/behavioral-analytics.md) |
| Skill extraction | Hybrid LLM extraction + embedding canonicalization, CV upload storage | [skill-extraction.md](../blob/main/docs/architecture/application-services/skill-extraction.md) |
| AI/ML & MLOps | Shared Ollama model serving (LLM + embeddings), MLflow evaluation harness | [ai-ml-and-mlops.md](../blob/main/docs/architecture/ai-ml-and-mlops.md) |
| Data platform | Postgres/pgvector, Neo4j knowledge graph, Redis, data quality, scale testing | [data-platform/](../tree/main/docs/architecture/data-platform) |
| Observability | Prometheus + cAdvisor + Grafana metrics; Loki + Promtail centralized logging | [observability-and-logging.md](../blob/main/docs/architecture/observability-and-logging.md) |

## Key design decisions

- **Simplest sufficient technique first, complexity only when measured as necessary.** Matching, skill-gap analysis, and course recommendations all shipped as deterministic, explainable baselines before embeddings or a graph model was introduced. Embeddings-blended ranking was only promoted to the default path after a controlled comparison showed it outperforming the rule-based baseline (see [Performance and Benchmarks](Performance-and-Benchmarks)).
- **Two-stage retrieve-then-score for anything at scale.** A pgvector ANN index narrows a population from potentially millions down to a few hundred plausible matches before scoring runs — validated at 1,000,000 candidates / 50,000 jobs, not assumed.
- **Service boundaries follow bounded contexts, not file-system convenience.** The matching API, behavioral analytics, and skill-extraction service are three independently deployable images, documented via [Architecture Decision Records](../tree/main/docs/adr).
- **Every architectural claim is backed by a measurement.** Real load tests and real defects found by running the system (a single-worker concurrency bottleneck, a multi-worker rate-limit counter bug, an N+1 query, an LLM-serving concurrency ceiling) are documented with their methodology.
- **Shared infrastructure, duplicated business logic.** Cross-cutting code (rate limiting, dependency wiring) is deliberately duplicated per service to avoid coupling one service's image to another's dependency surface. Structured logging is the one deliberate exception, since it has zero business logic.

## Technology stack

| Layer | Components |
|---|---|
| Ingress & identity | nginx (Load Balancer, 2× Reverse Proxy, API Gateway); Keycloak (OIDC SSO) |
| Application layer | Streamlit |
| Application services | FastAPI matching engine (4 uvicorn workers); FastAPI behavioral analytics; FastAPI skill extraction |
| AI/ML serving | Ollama — `qwen2.5:1.5b` (generation), `nomic-embed-text` + `all-minilm` (embeddings) |
| MLOps | MLflow (Postgres-backed experiment tracking) |
| Data platform | PostgreSQL 16 + pgvector; Neo4j 5 + Graph Data Science; Redis 7; SeaweedFS (S3-compatible object storage) |
| Observability | Prometheus + cAdvisor + Grafana; Loki + Promtail |
| Deployment targets | Docker Compose (local); Kubernetes (local `kind`, Kustomize); Azure-shaped Kustomize overlay (designed, not deployed) |

See **[Getting Started](Getting-Started)** to run it, and **[Security and Operations](Security-and-Operations)** for deployment status and known gaps.
