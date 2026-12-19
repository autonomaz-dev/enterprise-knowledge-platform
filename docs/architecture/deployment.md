# Deployment Architecture

## Environments
Use isolated development, test, staging and production environments with promotion through immutable artifacts. Production access must be least-privilege and auditable.

## Runtime topology
- API workloads: stateless, horizontally scalable services.
- Worker workloads: independently scaled ingestion, parsing, embedding and indexing workers.
- Async backbone: durable queue/event transport with retry, idempotency and dead-letter handling.
- Data services: managed relational/vector store, object storage, cache and optional graph/search stores.
- Platform services: identity, secrets, KMS, policy engine, telemetry and CI/CD.

## Reliability
Define service SLOs, dependency timeouts, bounded retries, circuit breakers, backpressure, graceful degradation and maintenance windows. Measure restore procedures; do not infer RTO/RPO from backup configuration alone.

## Delivery controls
Infrastructure as code, policy-as-code, signed build artifacts, dependency and container scanning, SBOM generation, environment approvals, deployment health checks and rollback procedures are required before production release.
