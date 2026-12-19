# Release Acceptance Criteria

A release is acceptable only when applicable criteria have evidence:

## Functional
- Ingestion is asynchronous, idempotent and recoverable.
- Source, asset, version and derived artifacts retain provenance.
- Retrieval supports exact and semantic matching and returns evidence.
- Answers validate citations and abstain when evidence is insufficient.

## Security and privacy
- No unauthorized cross-tenant access in API, database, graph, cache or agent paths.
- Source ACL revocation and deletion propagate to derived indexes.
- Secrets and sensitive content are absent from logs and test fixtures.
- Tool actions enforce identity, policy and approval requirements.

## Quality and operations
- Versioned evaluation datasets meet owner-approved quality thresholds.
- Load, failure-mode and restore tests meet documented SLO/RTO/RPO targets.
- Alerts, dashboards, runbooks and accountable owners are in place.
- Cost and latency are measured by tenant and workload.

Numeric thresholds must be approved and measured; do not treat proposed targets as achieved results.
