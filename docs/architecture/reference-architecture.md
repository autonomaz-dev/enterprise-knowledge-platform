# EKP Reference Architecture

## Logical planes
- Experience and consumers: knowledge portal, admin console, graph explorer, enterprise applications and copilots.
- Access plane: API gateway, identity propagation, policy enforcement, REST APIs, MCP tools and event interfaces.
- Knowledge plane: connectors, ingestion orchestration, document intelligence, knowledge engineering, embedding, retrieval, graph, context, memory and reasoning.
- Data plane: immutable source objects, relational metadata, vector and lexical indexes, graph store, cache and evaluation datasets.
- Control plane: tenant management, ontology/catalog, governance, security, evaluation, observability, AgentOps and FinOps.

## Query flow
Authenticate caller; resolve tenant and claims; evaluate policy; interpret and plan query; retrieve only authorized evidence from lexical, vector, metadata and graph sources; fuse and rerank; assemble bounded context; generate or reason; validate claims and citations; apply output policy; return answer, evidence, trace and usage metadata.

## Ingestion flow
Register source; establish connector identity and scope; synchronize changes; quarantine unsafe content; parse and classify; extract entities and relationships; preserve provenance and permissions; chunk and enrich; generate embeddings; update indexes and graph; publish lifecycle events; record quality and operational metrics.

## Deployment guidance
Deploy stateless APIs and workers independently. Isolate tenant data logically and, where risk or regulation requires, physically. Use private networking, managed secrets, encryption, durable queues and independently scalable stores. See deployment.md and security-architecture.md.

## Architecture decisions
Start with PostgreSQL, pgvector and full-text search. Add a dedicated graph database, search engine or streaming platform only when workload evidence and an ADR justify it.
