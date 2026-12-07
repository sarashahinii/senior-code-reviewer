# Additional review checks
- Correctness: invariants, boundary values, state transitions, serialization, compatibility, races, data loss, regression impact.
- Security: trust boundaries, server authorization, token storage, secret leakage, injection, unsafe links, PII logging, TLS and dependency risks. Do not assert vulnerability status without evidence.
- UI when applicable: lifecycle, subscriptions/controllers disposal, identity/keys, accessibility, localization/RTL, responsive layout, unnecessary rendering and blocking UI work. Distinguish static performance risk from measured bottleneck.
- Testing: unit tests for business rules, component tests for state/UI, integration tests for critical flows. Assess assertions and failure paths; avoid brittle implementation-detail tests. Inspect existing test conventions.
- Modern practices: inspect SDK constraints and resolved dependencies. Consult official documentation for the detected stack and resolved versions; see technology-context.md. Verify compatibility and freshness; report access limitations. Do not install or upgrade packages automatically.
- Release: flavor boundaries, environment configuration, signing/secrets handling and backward compatibility when relevant. Never inspect or print secret values unnecessarily.

- Security verdicts: loopback binding, small scope or absent credentials do not establish safety; assess reachable trust boundaries, browser origins, authorization and exposure assumptions. Label unknowns rather than blanket pass.
- Control flow: inspect fallback branches, destructive default operations, routing per method and typed validation across client/server. Trace malformed fields to actual consumers.
- Testing: prioritize regression coverage by severity and likelihood, not test count. Clean analyzer output does not prove runtime correctness. Separate absent lint config from absent behavioral tests. Do not infer visual impact from source alone without evidence.

- Backend/persistence: authorization per object and operation, transactions, constraints, migration safety, query amplification, pagination, connection and resource lifetime, request limits, timeouts and cancellation.
- Dependencies: resolved versions, support lifecycle, advisory applicability, reproducible installation, development versus runtime dependencies; avoid duplicate findings for shared remediation.
- Deployment: distinguish local/demo from exposed production, verify intended settings and trust boundaries. Missing optional feature is not a defect absent a requirement.
- Testability versus coverage: absence of tests is not proof code cannot be tested; counts are not coverage. Use risk-based tests and report actual execution only.

## Domain routing inventory
During scope discovery mark relevant domains, then evidence-check them during the main pass: correctness/control flow; SOLID/clean code; architecture/patterns; security/trust; failures/resilience; concurrency; state/lifecycle; data integrity/transactions; database/ORM; API/contracts; business rules; performance/scaling; memory/resources; testing/testability; configuration/environments; dependencies/supply chain; build/release; maintainability/extensibility; logging/observability; backward compatibility; language/runtime idioms. For scripts, check exit status propagation, conditional shell semantics, cleanup masking failure, artifact existence and secret handling. For initialization, trace partial failure and retry. Do not force irrelevant domains or require a specific paradigm. Record why sampled or unchecked, especially in Deep reviews. A missing test is not an observed behavioral failure.

## Focused specialist gates (v1.4)
For applicable security and resource/performance domains load security-and-trust.md and performance-and-resources.md once. Verify input variants separately, trace sensitive assets and resource ownership, and identify evidence gaps. Use risk-and-severity.md for all retained findings and remediation order. These gates share the existing main pass and targeted verification pass; do not re-read the repository wholesale.
