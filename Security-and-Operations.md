# Security and Operations

## Auth model

- No per-user authentication model exists in the schema — service-to-service calls (`api`, `analytics`, `extraction`) use a single static API key (`X-API-Key` header), checked via `secrets.compare_digest`.
- Human access to the demo UI is separately gated by real Keycloak OIDC SSO — a login gate on the UI, not a replacement for the API-key model. The two are independent mechanisms, not a layered permission model.
- Rate limiting via `slowapi`/Redis, keyed by API key (falling back to source IP), 100 req/min default.

Full threat model: [`docs/security-and-threat-model.md`](../blob/main/docs/security-and-threat-model.md). Every assumption made and why: [`docs/assumptions-register.md`](../blob/main/docs/assumptions-register.md).

## Known limitations (documented, not hidden)

This platform is explicitly **not** positioned as production-deployed or enterprise-hardened:

- No TLS anywhere in the stack yet.
- No secrets manager — configuration is via `.env` files and Kubernetes `Secret` placeholders.
- No multi-tenant authorization model (see Auth model above).
- **The LLM/embedding serving layer (Ollama) is a measured, unresolved concurrency bottleneck.** A single CPU-only instance with no `OLLAMA_NUM_PARALLEL` tuning serializes inference; real concurrent load testing showed throughput dropping and tail latency approaching the request timeout as concurrent load increased — see [Performance and Benchmarks](Performance-and-Benchmarks). The architectural remedy (GPU-backed inference, multiple replicas, or a request queue) is documented, not implemented.
- **Embedding computation has no live HTTP endpoint.** Embeddings are computed by a batch job (`embeddings-compute`), not exposed as an on-demand service.
- The behavioral-analytics and skill-extraction services each run a single application-server worker; only the matching API has the multi-worker configuration its own load test showed was necessary.
- Batch jobs are not yet wired into the centralized structured-logging pipeline.
- Postgres connection-pool headroom is real but bounded: `max_connections=100` against application services' combined SQLAlchemy pools leaves limited room before a connection pooler or a higher limit is required.

## Deployment targets

| Target | Status |
|---|---|
| Docker Compose (local) | **Verified end to end** — the authoritative local deployment manifest |
| Kubernetes, local `kind` cluster | **Verified end to end for the matching API** (Deployment, Service, HPA, 2–5 replicas). Other services have no complete manifests yet — a documented gap |
| Azure-shaped Kustomize overlay | **Designed, not deployed** — AKS/ACR/Azure Database for PostgreSQL/Azure Cache for Redis-shaped manifests; never run against a real Azure subscription (deliberate zero-cloud-cost choice) |
| Offline / air-gapped deployment | **Verified end to end** with zero network access |

## Observability

Prometheus + cAdvisor + Grafana for metrics, Loki + Promtail for centralized structured JSON logging across every always-on service (batch jobs not yet included). See [observability-and-logging.md](../blob/main/docs/architecture/observability-and-logging.md).

## CI/CD

Automated lint, test, and build on every change, including a fresh-volume smoke test and live-service checks (ingress round-robin, SSO token exchange, log ingestion).

## Backup / recovery

`pg_dump`/`pg_restore` scripts with a verified restore cycle; equivalent backup/restore scripts for the Ollama model cache, since re-pulling multi-gigabyte model weights is expensive to repeat. See [`docs/operations/backup-and-recovery.md`](../blob/main/docs/operations/backup-and-recovery.md).

Back to **[Home](Home)** · **[Architecture](Architecture)**.
