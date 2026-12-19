# Reference Architecture Review: Enterprises RAG Platform

- **Reference repository:** https://github.com/emmanuelmassawe/Enterprises-Rag-Platform
- **Reviewed for:** AutonomaZ Enterprise Knowledge Platform (EKP)
- **Review date:** 2026-12-19
- **Relationship:** Independent architecture study and implementation reference. This document does not imply endorsement, affiliation, or reuse of source code.

## 1. Executive summary

The reference project is a useful implementation-level example of a tenant-aware RAG application. Its documented design combines a Next.js backend-for-frontend, FastAPI services, an independent ingestion worker, PostgreSQL with pgvector and full-text search, private object storage, Redis, Gemini provider adapters, and observability integrations.

Its strongest architectural ideas are the separation of ingestion from query serving, explicit tenant isolation, provenance-aware document processing, hybrid retrieval, citation validation, and a layered/hexagonal service design.

For AutonomaZ, treat it as a **RAG implementation reference**, not as the complete target architecture for an enterprise knowledge platform. EKP should extend the pattern into governed knowledge engineering, source-permission-aware retrieval, ontology and graph capabilities, evaluation, policy enforcement, operational resilience, and measurable business value.

## 2. Documented architecture at a glance

| Area | Reference design documented by the project | EKP interpretation |
|---|---|---|
| Experience / BFF | Next.js BFF | Keep experience clients separate from knowledge services |
| API | FastAPI | Adopt API-first, versioned domain services |
| Ingestion | Independent asynchronous worker | Preserve ingestion/query workload isolation |
| Primary data | PostgreSQL, pgvector, full-text search, RLS | Strong MVP foundation; add specialized stores only when justified |
| Files | Private object storage | Retain immutable source objects and versioned derivatives |
| Cache / state | Redis with durable-state and evictable-cache separation | Define explicit durability, TTL, and invalidation contracts |
| Models | Gemini adapters | Use provider-neutral model and embedding interfaces |
| Retrieval | Dense + lexical retrieval with reciprocal-rank fusion | Add reranking, metadata, graph and temporal strategies incrementally |
| Answer quality | Bounded context, citations, validation and refusal on weak evidence | Make evidence policy and claim-level citation validation first-class |
| Streaming | Server-sent events | Standardize streaming and cancellation contracts |
| Security | Tenant-scoped data and RLS | Extend to source ACL propagation, ABAC and graph-edge authorization |
| Observability | LangSmith metadata, OpenTelemetry / Prometheus / Grafana | Add end-to-end trace, quality, security and unit-cost telemetry |

*This table summarizes project documentation; it is not an independent verification of a live deployment.*

## 3. Patterns worth adopting

1. **Separate ingestion from online query serving.** Parsing, OCR, chunking and embedding are resource-intensive and should not compete unpredictably with interactive retrieval.
2. **Use a layered architecture.** Keep API and worker adapters outside application services; express domain dependencies through ports and interfaces.
3. **Preserve provenance.** Track source identifiers, versions, transformations, chunks and citations so an answer can be traced to its evidence.
4. **Combine lexical and semantic retrieval.** Hybrid retrieval improves coverage for exact identifiers, names and domain terminology as well as semantic questions.
5. **Enforce tenant boundaries in the data layer.** RLS is a useful defense-in-depth control, but must be paired with application authorization and negative cross-tenant tests.
6. **Validate citations and abstain.** A fluent answer is not sufficient; evidence must support the claims, and insufficient evidence should produce a clear abstention.
7. **Treat cache eligibility as an authorization decision.** Cached results must be revalidated against tenant, identity, policy and source-permission context.
8. **Instrument the full lifecycle.** Correlate ingestion, retrieval, generation, policy decisions, latency, token usage and cost without leaking sensitive content into telemetry.

## 4. Gaps to address before enterprise-scale adoption

The following are capability gaps or readiness questions identified from the repository's architecture, status, technical-debt, evaluation, security and owner-decision documentation. They should be validated against the current implementation before being treated as current defects.

### 4.1 Enterprise source connectivity and authorization

- Production connectors for SharePoint, Google Drive, Confluence, Slack / Teams, Salesforce, ServiceNow, GitHub and enterprise data platforms.
- Source ACL synchronization and permission-aware retrieval at document, page, row and chunk level.
- Incremental sync, webhook/change-feed processing, deletion propagation, retention and legal-hold handling.
- Connector health, rate-limit handling, replay, dead-letter queues and reconciliation.

### 4.2 Knowledge engineering and GraphRAG

- Canonical enterprise ontology and entity/relationship model.
- Entity resolution, deduplication, relationship extraction and human review.
- Temporal and provenance-aware graph updates.
- Multi-hop graph retrieval and graph/vector/lexical retrieval fusion.
- Graph tenant isolation and authorization across both nodes and edges.

### 4.3 Evaluation and trust

- Owner-approved, versioned evaluation datasets and release gates.
- End-to-end retrieval and answer benchmarks with explicit quality thresholds.
- Citation precision/recall, groundedness, refusal correctness and freshness measures.
- Live-model adversarial testing for prompt injection, data exfiltration and cross-tenant leakage.
- Regression suites for connector permissions, deletion, cache isolation and model/provider changes.

### 4.4 Production operations

- Staging environment and deployment topology documented and verified.
- Backup restoration drills with measured RPO/RTO.
- Load, soak, spike and concurrency testing.
- Fault injection for database, cache, object store, model provider and worker dependencies.
- Alert delivery, escalation paths, on-call ownership and runbooks.
- Provider privacy, retention, region, DPA, spend limits and kill-switch decisions.

### 4.5 Product and business capabilities

- Knowledge freshness and source-of-truth stewardship.
- Business-domain ownership, data classification and lifecycle governance.
- Knowledge quality scorecards and user feedback loops.
- Usage attribution, tenant budgets, cost per successful answer and FinOps controls.
- Value measures such as time saved, case resolution, reduced search effort and decision cycle time.

## 5. Recommended target evolution for AutonomaZ EKP

| Evolution stage | Capability increment | Exit evidence |
|---|---|---|
| 1. Secure RAG foundation | Tenant isolation, ingestion, hybrid retrieval, provenance, citations | Security tests and baseline retrieval/answer evaluation |
| 2. Advanced RAG | Query planning, metadata filters, reranking, parent-child and temporal retrieval | Reproducible benchmark gains without permission regressions |
| 3. Enterprise connectors | Incremental sync, source ACLs, deletion and lifecycle propagation | Connector reconciliation and authorization test evidence |
| 4. Knowledge Graph | Ontology, entity resolution, graph store and graph retrieval | Curated graph quality and multi-hop evaluation |
| 5. Context and memory | User/session/task context with explicit consent, retention and isolation | Memory policy tests, deletion and explainability |
| 6. Agentic knowledge | MCP tools, controlled planning and agent workflows | Tool authorization, approval, traceability and agent evals |
| 7. Knowledge intelligence | Decision support, knowledge health and business-value telemetry | Domain-owner acceptance and measured outcome reporting |

## 6. Target EKP architecture principles

- **Knowledge is a governed product:** every knowledge asset has an owner, source, classification, lifecycle and quality state.
- **Authorization precedes retrieval:** identity and source permissions constrain every retrieval path, including graph traversal, cache hits and agent tools.
- **Evidence is a first-class object:** answers retain claim-to-source traceability, version and freshness metadata.
- **Stores are selected by workload:** begin with PostgreSQL, pgvector and full-text search; introduce a graph database or dedicated search engine only when measured requirements justify the operational cost.
- **Models are replaceable:** provider adapters isolate model, embedding and reranking dependencies.
- **Agents do not bypass policy:** MCP, A2A and internal tools use the same identity, policy, audit and approval controls as APIs.
- **Evaluation is continuous:** quality, safety, latency and cost are release criteria, not post-launch activities.
- **Value is measured:** connect knowledge usage to operational outcomes rather than relying on query counts alone.

## 7. Suggested implementation decisions

1. Use the reference project's PostgreSQL + pgvector + full-text pattern for the first EKP release, subject to workload benchmarking.
2. Keep ingestion workers asynchronous and independently scalable.
3. Establish a canonical knowledge asset, source, version, segment, entity, relationship, policy, citation and evaluation model before adding multiple connectors.
4. Implement source-level authorization and deletion propagation before broad enterprise connector rollout.
5. Add GraphRAG only after ontology and entity-quality controls exist; do not equate adding a graph database with delivering GraphRAG.
6. Make evaluation datasets, thresholds and security regression tests mandatory in CI/CD.
7. Define SLOs, RTO/RPO, provider controls, alert ownership and operational runbooks before production claims.
8. Preserve a clear distinction between the reference project's documented capabilities and EKP's independently implemented and verified capabilities.

## 8. Reference documentation reviewed

The assessment draws on the reference repository's published documentation:

- [Repository](https://github.com/emmanuelmassawe/Enterprises-Rag-Platform)
- `docs/ARCHITECTURE.md` — architecture, service boundaries, ingestion and query paths.
- `docs/PROJECT_STATUS.md` — project-reported implementation status and test/quality claims.
- `docs/TECH_DEBT.md` — outstanding engineering and operational work.
- `docs/PRODUCTION_READINESS.md` — deployment and operational readiness checklist.
- `docs/EVALUATION.md` — retrieval and answer evaluation approach.
- `docs/AI_SECURITY.md` — AI and application security controls and limitations.
- `docs/OWNER_DECISIONS.md` — decisions and provider/operational inputs requiring owner confirmation.

Where details are described as project-reported, they should be independently tested before being used as evidence of production readiness.

## 9. Attribution and reuse note

This document is an architectural analysis and set of recommendations. It does not copy source code from the reference repository. Before reusing any code, diagrams, text or other assets, inspect the upstream repository's license and comply with its terms. If no applicable license is present, do not assume that public availability grants permission to copy or redistribute its contents.

---
*Prepared for the AutonomaZ Enterprise Knowledge Platform architecture reference library.*
