# Security Architecture

## Security objectives
Confidentiality, integrity, availability, tenant isolation, source-permission fidelity, evidence integrity and auditable agent actions.

## Identity and authorization
Use OIDC/OAuth2 with propagated workload and user identity. Combine RBAC with ABAC attributes such as tenant, source, classification, purpose and business domain. Enforce authorization at API, service, data, graph, cache and tool boundaries. Source ACLs must be synchronized and checked at retrieval time.

## Data protection
Encrypt data in transit and at rest; use managed key services and secret rotation. Classify data, minimize collection, define retention and deletion workflows, and redact sensitive telemetry. Keep customer content out of logs by default.

## AI-specific controls
Treat retrieved content as untrusted input. Defend against prompt injection, indirect instructions, data exfiltration and unsafe tool use. Separate system policy from retrieved text, constrain tools, validate outputs and citations, and require approvals for consequential actions.

## Assurance
Map controls to applicable NIST AI RMF, NIST CSF, OWASP LLM guidance, ISO 27001/42001 and SOC 2 requirements as appropriate. Framework mapping is not certification. Test cross-tenant isolation, permission revocation, deletion, injection resistance and audit integrity continuously.
