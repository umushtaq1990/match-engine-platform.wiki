# Getting Started

## Bring up the stack

```sh
cp .env.example .env
docker compose up -d --build
docker compose run --rm migrate
docker compose run --rm seed
docker compose run --rm ollama-pull   # pulls the LLM/embedding models used by extraction
```

This starts every always-on service (ingress, application APIs, Ollama, MLflow, Postgres/Neo4j/Redis/SeaweedFS, observability stack). Batch jobs (data-quality checks, embedding computation, knowledge-graph sync, extraction evaluation, synthetic CV generation) are separate profiled one-off jobs — the full list and invocation pattern is in [`docs/README.md`](../blob/main/docs/README.md).

## Entry points

| Endpoint | URL | Notes |
|---|---|---|
| Application entry point | `http://localhost:8080` | Load Balancer — the real public entry point; redirects to Keycloak login |
| Grafana (metrics + logs) | `http://localhost:3000` | Anonymous viewer access enabled locally |
| MLflow | `http://localhost:5000` | Experiment tracking |
| Neo4j Browser | `http://localhost:7474` | Knowledge graph |

## Logging in

The demo UI sits behind a real Keycloak OIDC Authorization Code login flow, not a mocked gate. Seeded test users (`candidate` / `employer`) and the full login-flow walkthrough — including a non-obvious cookie/browser nuance discovered during verification — are documented in [ingress-and-identity.md](../blob/main/docs/architecture/ingress-and-identity.md).

## Other deployment paths

- **Kubernetes** (local `kind` cluster, Kustomize) — verified end to end for the matching API (Deployment/Service/HPA, 2–5 replicas): [`docs/operations/kubernetes.md`](../blob/main/docs/operations/kubernetes.md)
- **Offline / air-gapped bundle** — verified end to end with zero network access: [`docs/operations/offline-deployment.md`](../blob/main/docs/operations/offline-deployment.md)
- **Azure-shaped Kustomize overlay** — designed, not deployed against a real subscription (a deliberate zero-cloud-cost choice)

## Repository layout

```
app/            FastAPI services, Streamlit frontend, batch jobs, shared logging package
docker/         Dockerfiles and per-service config (nginx, Keycloak, Loki/Promtail, Grafana, Prometheus)
docs/           Architecture docs by layer, operations docs, ADRs, architecture diagrams
k8s/            Kustomize base manifests and local/Azure-shaped overlays
alembic/        Database migrations
tests/          Unit tests and real-transaction database tests
scripts/        Load testing, backup/restore, offline-bundle packaging
```

Full documentation index: [`docs/README.md`](../blob/main/docs/README.md). Back to **[Home](Home)** · **[Architecture](Architecture)**.
