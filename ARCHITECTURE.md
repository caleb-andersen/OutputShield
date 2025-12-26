# OutputShield Architecture Decisions (Step 0)

This document captures the initial architectural decisions for the OutputShield API (ASP.NET Core, .NET 8). It is intended to be reviewed and approved before Step 0 is checked off. The goal of this architecture is to support a **developer-first LLM reliability and hallucination-mitigation API** with strong guarantees around traceability, refusal, and auditability.

---

## 1) Platform and Runtime

- Language/runtime: C# on .NET 8 (ASP.NET Core).
- Hosting: Azure App Service (initial target).
- Containerization: Docker support planned from the outset to enable future migration to Azure Container Apps or Kubernetes if required by scale or enterprise customers.
- Environment tiers: dev, staging, prod.

**Decision rationale:** App Service offers the fastest path to production for an API-first SaaS, while container support ensures future portability without early overengineering.

---

## 2) Data Storage

- Primary database: Azure PostgreSQL (Flexible Server).
- Cache / short-lived data: Azure Cache for Redis.
- Secrets management: Azure Key Vault.

**Rationale:** PostgreSQL is chosen for its strong JSON/JSONB support and flexible schema evolution, which is well-suited for storing structured verification results, audit records, and evolving metadata.

---

## 3) Observability and Auditability

- Logs, metrics, and traces: OpenTelemetry with Azure Monitor (Application Insights).
- Correlation: W3C trace context propagated end-to-end.
- Audit correlation: A first-class `audit_id` is generated per verification request and included in:
  - API responses
  - Logs
  - Persisted audit records

**Key principle:** Audit events are first-class product data, not just logs. They must be queryable independently to support debugging, compliance, and enterprise trust requirements.

---

## 4) Security

- Authentication: API key per customer (header-based).
- API key lifecycle:
  - Keys are rotatable and revocable.
  - Future support planned for scoped API keys (e.g., verify-only, read-only, admin).
- Encryption at rest: Provided by managed Azure services (PostgreSQL, Redis, Key Vault).
- LLM provider API keys:
  - Stored encrypted in Azure Key Vault.
  - Never logged or exposed in responses.
- Network security:
  - Public access restricted in production.
  - Private endpoints enabled where applicable.

**Non-goal (explicit):** OAuth or enterprise SSO is out of scope for initial versions but may be introduced later based on demand.

---

## 5) API Contracts

- API style: RESTful JSON over HTTPS.
- OpenAPI specification: Generated directly from ASP.NET Core controllers.
- Versioning strategy: `/v1` URL prefix for stable APIs.
- Response guarantees:
  - All responses are strictly structured JSON.
  - No free-form or unstructured text responses are returned by the API.

**Design principle:** The API contract itself enforces determinism and structure, aligning with OutputShield’s hallucination-prevention goals.

---

## 6) Background Processing

- Queueing mechanism: Azure Storage Queues (initial choice).
- Worker model: .NET 8 hosted background services (in-process or separate worker app if needed).

**Background jobs are used for:**
- Non-blocking persistence of audit records
- Secondary or deferred verification steps
- Cleanup or retention enforcement tasks

Azure Service Bus is explicitly deferred until advanced routing, ordering, or enterprise messaging guarantees are required.

---

## 7) Tenancy Model

- Tenancy strategy: Logical single-tenant per API key.
- Tenant isolation:
  - `tenant_id` is attached to all persisted records.
  - All data access is filtered by tenant context.

- Frontend interaction:
  - Bubble.io acts strictly as a client (marketing site, dashboard, API key management UI).
  - All authentication, authorization, and tenancy enforcement lives exclusively in the API.

**Key rule:** The backend must not depend on Bubble.io for security or authorization logic.

---

## 8) Deployment and CI/CD

- CI pipeline: GitHub Actions
  - Restore
  - Build
  - Test
- CD pipeline: GitHub Actions → Azure App Service
- Infrastructure provisioning: Azure Portal initially; Infrastructure-as-Code may be introduced later.

---

## 9) Resolved Architecture Decisions

- Hosting target: **Azure App Service (initial), with container readiness for future Azure Container Apps**.
- Database choice: **Azure PostgreSQL** (preferred for JSON-heavy audit and verification data).
- Queue choice: **Azure Storage Queues** (simpler operational model for early stages).
- Secrets management:
  - Development: .NET User Secrets.
  - Staging/Production: Azure Key Vault only.

All previously open questions are considered resolved for Step 0.

---

## 10) Failure, Refusal, and Non-Goals

### Failure and Refusal Strategy

- The API may explicitly refuse to answer when verification criteria cannot be met.
- Refusal is considered a **successful outcome**, not an error.
- Clients must handle outcomes such as:
  - `VERIFIED`
  - `PARTIALLY_VERIFIED`
  - `CANNOT_VERIFY`
  - `REFUSED`

### Explicit Non-Goals (Initial Versions)

- OutputShield does not train, fine-tune, or host proprietary LLMs.
- OutputShield is not a general-purpose chatbot platform.
- OutputShield does not guarantee factual correctness, only verified, traceable, or explicitly refused outputs.

---

## 11) Acceptance Criteria for Step 0

Step 0 is complete when:
- This document is reviewed and approved.
- All architectural decisions above are accepted as the baseline.
- The project proceeds to initial domain modeling and API surface definition.
