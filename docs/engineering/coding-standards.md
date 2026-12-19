# Coding Standards

- Prefer typed interfaces, small cohesive modules and explicit dependency injection.
- Keep domain and application layers independent of web frameworks and persistence implementations.
- Validate external input at boundaries; use schema versioning for persisted and exchanged data.
- Use structured logging with correlation IDs and sensitive-field redaction.
- Apply timeouts, bounded retries and idempotency to external calls.
- Add tests for authorization, tenant boundaries, error handling and lifecycle behavior.
- Pin dependencies, scan vulnerabilities and produce an SBOM for releases.
- Document non-obvious decisions and operational procedures.
