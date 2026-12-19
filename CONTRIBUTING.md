# Contributing

Thank you for contributing to AutonomaZ Enterprise Knowledge Platform (EKP).

## Workflow
1. Open or reference an issue describing the problem, user impact and acceptance criteria.
2. Create a focused branch and keep changes small and reviewable.
3. Add or update tests, contracts, documentation and threat considerations with each change.
4. Run formatting, linting, type checks, unit tests, integration tests and relevant security/evaluation suites.
5. Submit a pull request with context, design decisions, operational impact, screenshots or traces where relevant, and rollback notes.

## Engineering expectations
- Keep domain logic independent of infrastructure adapters.
- Enforce tenant and source authorization on every access path.
- Preserve provenance, versioning and deletion semantics.
- Never commit credentials, customer content, secrets or unredacted production traces.
- Treat prompts, models, embeddings, datasets and retrieval settings as versioned artifacts.
- Document material design choices as ADRs.
- Do not claim production readiness without test evidence and operational sign-off.

## Pull request checklist
- [ ] Acceptance criteria are met.
- [ ] Tests cover normal, failure and authorization paths.
- [ ] API/event contracts and schemas are updated where needed.
- [ ] Security, privacy, accessibility and cost impacts are considered.
- [ ] Observability, runbooks and rollback are addressed.
- [ ] Evaluation results are recorded for AI behavior changes.

## License
The repository license is pending an explicit maintainer decision. Do not assume permission to reuse or redistribute code until LICENSE is finalized.
