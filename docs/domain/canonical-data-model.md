# Canonical Data Model

## Required entities
Tenant; Organization; KnowledgeSource; Connector; KnowledgeAsset; AssetVersion; ContentSegment; Chunk; Embedding; Entity; Relationship; OntologyConcept; Collection; AccessPolicy; Principal; Conversation; Memory; RetrievalTrace; Citation; Decision; Feedback; EvaluationRun; AuditEvent.

## Common metadata
Stable ID, tenant ID, created/updated timestamps, owner, classification, lifecycle state, provenance, schema version and retention policy. Versioned content includes source URI/ID, checksum, source version, effective time and transformation lineage.

## Isolation rules
Tenant identity is mandatory on all tenant-owned records and relationship edges. Composite keys and database policies must prevent cross-tenant joins. Authorization filters must be applied before ranking and context assembly, not only after answer generation.
