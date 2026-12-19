# ADR-0003: Provider-Neutral Model Adapters

- Status: Proposed
- Context: Model and embedding providers differ in privacy, regions, latency, cost and capabilities.
- Decision: Define provider interfaces for generation, embeddings, reranking and document intelligence; keep provider-specific configuration outside domain logic.
- Consequences: Adapter contract tests and model/version telemetry are required. Portability does not imply identical model behavior.
