# AutonomaZ Enterprise Knowledge Platform (EKP)

A governed enterprise knowledge foundation for ingestion, knowledge engineering, hybrid retrieval, GraphRAG, context, memory and policy-controlled agent services.

## Platform direction

EKP transforms enterprise information into connected, permission-aware knowledge and makes that knowledge available to copilots, agents, business applications and industry platforms through governed APIs and events. It is a shared knowledge platform—not a single end-user copilot.

**North star:** Information → Knowledge → Context → Understanding → Decisions → Actions → Measured Value.

## Repository map

- `docs/architecture/` — vision, reference architecture, C4, deployment, security and data architecture.
- `docs/domain/` — knowledge domain, ontology, canonical data model and capability model.
- `docs/engineering/` — API/event contracts, coding standards and architecture decision records.
- `docs/governance/` — ownership, classification, retention, stewardship and policy.
- `docs/evaluation/` — retrieval, groundedness, security and agent evaluation.
- `docs/operations/` — SLOs, runbooks, backup/restore, DR and incident response.
- `docs/implementation/` — roadmap, prioritized backlog and release acceptance criteria.
- `apps/` — knowledge portal, admin console and graph explorer.
- `services/` — ingestion, document intelligence, knowledge engineering, retrieval, graph, context, memory, reasoning, orchestration, governance, evaluation and observability.
- `packages/` — shared domain models, schemas, contracts, provider adapters, security and telemetry SDKs.
- `connectors/` — enterprise source integrations.
- `agents/` — discovery, research, retrieval, graph reasoning and governance agents.
- `ontology/` — core, enterprise and industry vocabularies and mappings.
- `infrastructure/` — Terraform, Kubernetes, Docker and observability assets.
- `evaluations/` — datasets and repeatable quality/security/agent benchmarks.
- `labs/`, `demos/`, `examples/` — learning and reference implementations.
- `tests/` — unit, integration, contract, security, performance and end-to-end suites.

## Architecture principles

1. Authorize before retrieval; enforce tenant and source ACLs across vector, lexical, graph, cache and agent paths.
2. Preserve source provenance, versions, lineage and citation traceability.
3. Treat knowledge assets, ontology and memory as governed products with owners and lifecycle policies.
4. Keep models and infrastructure replaceable behind stable contracts.
5. Make evaluation, security assurance, observability and FinOps continuous engineering disciplines.
6. Start with PostgreSQL, pgvector and full-text search; add specialized stores only when measured requirements justify them.

## Architecture reference

- [Enterprises RAG Platform — architecture review](docs/references/enterprises-rag-platform-review.md)
- [Architecture vision](docs/architecture/vision.md)
- [Reference architecture](docs/architecture/reference-architecture.md)
- [Canonical data model](docs/domain/canonical-data-model.md)
- [Ontology](docs/domain/ontology.md)
- [Implementation roadmap](docs/implementation/roadmap.md)
- [Initial backlog](docs/implementation/backlog.md)
- [Release acceptance criteria](docs/implementation/acceptance-criteria.md)

## Status

This repository currently establishes the architecture and delivery blueprint. Directories and documentation do not imply that corresponding services, integrations or production controls have been implemented. Track implementation status through issues, tests, evaluation reports and release evidence.

## Contributing and licensing

See [CONTRIBUTING.md](CONTRIBUTING.md). The repository currently uses an all-rights-reserved placeholder pending an explicit maintainer license decision; do not assume open-source reuse rights.
