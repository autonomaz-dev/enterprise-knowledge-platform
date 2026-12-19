# API Contracts

All public APIs are versioned under /v1, use JSON, propagate correlation IDs and return structured errors. Authentication and tenant context are mandatory except for explicitly public health endpoints.

## Initial resources
- POST/GET /v1/sources — register and inspect sources.
- POST /v1/ingestion/jobs — submit ingestion work.
- GET /v1/knowledge/assets/{asset_id} — retrieve authorized asset metadata.
- POST /v1/retrieval/search — retrieve evidence.
- POST /v1/rag/query — grounded answer generation.
- POST /v1/graph/query — authorized graph traversal.
- POST /v1/context/assemble — construct bounded task context.
- POST/GET /v1/memory — create and retrieve policy-scoped memory.
- POST /v1/evaluations — launch evaluation runs.
- POST /v1/feedback — submit answer feedback.

## Response envelope
Return status, result, evidence/citations, policy decision reference, trace ID, model and pipeline versions, latency and usage metadata. Never expose internal secrets or unauthorized source metadata. Detailed OpenAPI schemas will live alongside service implementations in packages/api-contracts.
