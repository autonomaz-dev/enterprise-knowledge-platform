# Knowledge Domain Model

## Core aggregates
Tenant, Organization, KnowledgeSource, KnowledgeAsset, AssetVersion, ContentSegment, Entity, Relationship, Ontology, AccessPolicy, Conversation, Memory, RetrievalTrace, Citation, Feedback and EvaluationRun.

## Lifecycle states
Sources: pending, connected, healthy, degraded, disabled. Assets: discovered, quarantined, processing, indexed, stale, archived, deleted. Derived artifacts must carry source version and pipeline version.

## Invariants
Every asset belongs to a tenant and has provenance, ownership, classification and lifecycle state. Every retrieval result is authorized for the caller. Every answer citation resolves to a retained source version and location. Every memory has purpose, owner, scope, retention and deletion behavior.
