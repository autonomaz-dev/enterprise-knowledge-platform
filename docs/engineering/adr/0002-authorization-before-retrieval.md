# ADR-0002: Authorize Before Retrieval

- Status: Proposed
- Context: Filtering unauthorized content after retrieval or generation risks leakage through ranking, snippets, citations, cache and model context.
- Decision: Resolve caller identity and policy before candidate retrieval; apply source ACL and tenant filters at every retrieval backend and revalidate cache entries.
- Consequences: Connectors synchronize permissions; tests cover revocation, graph edges and derived indexes. Secure policy evaluation may add latency.
