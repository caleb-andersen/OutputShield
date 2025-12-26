# OutputShield API Roadmap (Production-Ready)

Use this checklist to track progress. Each step is complete only when its
explicit “check off” criteria are met.

- [ ] Step 0 — Project skeleton + decisions
  - Scope: confirm stack choices (ASP.NET Core + EF Core + Postgres + Redis +
    OpenTelemetry), API versioning, auth strategy, tenancy model.
  - Outputs: architecture decision record (ADR), repo conventions, environment
    matrix (dev/stage/prod).
  - Check off when: decisions are written in a single doc (e.g.
    `ARCHITECTURE.md`) and reviewed/approved.

- [ ] Step 1 — Domain model & contracts
  - Scope: define core domain types: AnswerStatus, Claim, VerificationIssue,
    Policy, AuditRecord, ConfidenceSummary.
  - Outputs: API request/response schemas for `/v1/reason`, `/v1/verify`,
    `/v1/policies`, `/v1/audit/{id}`.
  - Check off when: OpenAPI spec (first draft) is generated and includes all
    endpoints + schemas.

- [ ] Step 2 — Policy engine v1
  - Scope: implement simple rule evaluator (e.g., expression rules like
    `dosage_mg <= 100`), policy CRUD.
  - Outputs: rule parser, evaluator, persistence in Infrastructure.
  - Check off when: unit tests pass for rule evaluation + `/v1/policies` CRUD
    works locally.

- [ ] Step 3 — Reasoning controller + claim extraction
  - Scope: build the internal orchestration that asks the model for structured
    claims, enforces “no free‑text,” and validates schema.
  - Outputs: LLM adapter interface, OpenAI adapter, JSON schema validation.
  - Check off when: `/v1/reason` returns ANSWERED|PARTIAL|CANNOT_VERIFY with
    claims in a local integration test.

- [ ] Step 4 — Verification engine v1
  - Scope: implement logical consistency, structural checks, and
    self-consistency (multi-pass agreement).
  - Outputs: verification pipeline, per-claim verdicts and issues.
  - Check off when: `/v1/verify` flags unsupported claims in fixture tests.

- [ ] Step 5 — Confidence calibration
  - Scope: compute confidence from claim coverage + verification passes +
    assumption count.
  - Outputs: confidence model + deterministic rules.
  - Check off when: confidence fields are present and deterministically
    computed in `/v1/reason` responses.

- [ ] Step 6 — Audit & telemetry
  - Scope: persist audit records for every request/response (including model
    metadata and verification results).
  - Outputs: audit schema + `/v1/audit/{id}` endpoint.
  - Check off when: any request yields an `audit_id` and audit retrieval works.

- [ ] Step 7 — Security & key management
  - Scope: API key auth, encrypted storage of user LLM keys, per-request
    isolation.
  - Outputs: key vault integration (local dev can use a stub), rate limiting,
    request logging.
  - Check off when: authenticated requests succeed; unauthenticated fail; keys
    are encrypted at rest.

- [ ] Step 8 — Optional retrieval layer (modular)
  - Scope: plug-in retrieval with strict citation enforcement (no citations →
    no claim).
  - Outputs: retrieval adapter, citation validation, config switch per request.
  - Check off when: retrieval-required requests refuse without citations.

- [ ] Step 9 — Production hardening
  - Scope: CI/CD, health checks, OpenTelemetry traces/logs/metrics, structured
    error responses, perf budgets.
  - Outputs: pipeline, deploy scripts, SLOs.
  - Check off when: CI passes, health endpoint responds, and telemetry appears
    in dev stack.

- [ ] Step 10 — Compliance & readiness
  - Scope: audit trail completeness, data retention settings, security review,
    load tests.
  - Outputs: compliance checklist, load test report, launch runbook.
  - Check off when: load test meets SLOs and launch runbook is complete.
