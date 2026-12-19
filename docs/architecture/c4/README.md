# C4 Architecture Views

Maintain versioned C4 views for EKP:

- **L1 — System Context:** EKP and its users, enterprise sources, identity providers and consuming systems.
- **L2 — Containers:** portal, API/access plane, ingestion workers, knowledge services, data stores and control plane.
- **L3 — Components:** service-level responsibilities and ports/adapters.
- **L4 — Code:** selected critical components where implementation complexity warrants it.

Keep diagrams aligned with deployed reality. Each diagram should identify trust boundaries, tenant context, authorization points, data flows and external dependencies. Mermaid source is preferred for reviewable diagrams.
