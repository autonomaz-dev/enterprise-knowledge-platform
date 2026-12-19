# Event Contracts

Events are versioned, tenant-scoped and schema-validated. Every event includes event_id, event_type, schema_version, occurred_at, tenant_id, producer, correlation_id and causation_id.

## Initial event types
source.registered; source.sync.requested; source.sync.completed; asset.discovered; asset.quarantined; asset.version.created; asset.deleted; ingestion.job.started; ingestion.job.completed; ingestion.job.failed; knowledge.entity.upserted; knowledge.relationship.upserted; index.refresh.requested; policy.changed; evaluation.completed; feedback.received.

Consumers must be idempotent. Use bounded retries, dead-letter queues, replay controls and explicit ordering assumptions. Do not place raw sensitive document content in event payloads; reference secured objects by identifier.
