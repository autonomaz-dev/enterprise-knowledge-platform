# ADR-0001: Start with PostgreSQL, pgvector and Full-Text Search

- Status: Proposed
- Context: EKP needs transactional metadata, tenant isolation, semantic retrieval and lexical retrieval in its first increment.
- Decision: Begin with PostgreSQL, pgvector and PostgreSQL full-text search behind storage and retrieval interfaces.
- Consequences: Lower operational complexity for MVP; benchmark scale and workload isolation. Introduce dedicated graph/search infrastructure only through a measured ADR.
- Revisit when: query volume, index scale, graph traversal or operational isolation exceed demonstrated capabilities.
