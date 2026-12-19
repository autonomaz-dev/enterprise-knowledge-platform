# Data Architecture

## Data domains
Source registry; knowledge assets and versions; content segments; entities and relationships; ontology; access policies; conversations and memory; retrieval traces; citations; feedback; evaluation runs; audit events.

## Storage roles
- Object storage: immutable source files and versioned derived artifacts.
- PostgreSQL: tenant metadata, source registry, lifecycle, policy references and transactional state.
- pgvector: embedding similarity index where appropriate.
- Full-text search: lexical retrieval and exact-match discovery.
- Graph store: optional entity/relationship traversal when justified.
- Redis: bounded ephemeral cache and coordination only; durable state belongs in durable stores.

## Data lifecycle
Register, ingest, validate, classify, version, index, publish, update, archive and delete. Propagate source deletion and permission changes to every derived representation, including chunks, embeddings, graph edges, caches and backups according to policy.

## Data quality
Track completeness, freshness, duplication, parse quality, entity resolution confidence, provenance coverage, permission coverage and index consistency. Preserve lineage from source version to every derived artifact.
