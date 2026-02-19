# Model Router Project Plan (OpenRouter-Inspired)

## 1) Goal
Build a production-ready **Model Router** that offers one API endpoint for calling multiple LLM providers (OpenAI, Anthropic, Google, open-source endpoints), with routing policies for cost, latency, quality, and reliability.

---

## 2) Product Scope

### In Scope (Phase 1)
- Unified Chat Completions API compatible with common OpenAI-style request/response shapes.
- Provider abstraction layer for at least 3 providers.
- Dynamic routing engine with configurable strategies:
  - preferred provider/model list
  - lowest-cost route
  - lowest-latency route
  - failover route on timeout/error/rate-limit
- API key management and per-tenant usage accounting.
- Token/cost estimation and request logging.
- Observability (metrics, logs, traces).
- Admin configuration for routes and model metadata.

### Out of Scope (Phase 1)
- Fine-tuning orchestration.
- Training pipelines.
- Full enterprise SSO/SCIM.

---

## 3) Architecture Overview

### Core Components
1. **Gateway API**
   - Authenticates client API keys.
   - Validates request schemas.
   - Applies quotas/rate limits.

2. **Routing Engine**
   - Resolves candidate providers/models.
   - Scores options using policy weights (cost, latency, quality, health).
   - Selects primary + fallback chain.

3. **Provider Adapters**
   - Normalizes request/response formats.
   - Handles provider-specific parameters and auth.
   - Supports streaming and non-streaming calls.

4. **Policy & Config Service**
   - Stores model catalog, provider capabilities, pricing, routing policies.
   - Enables per-tenant and per-endpoint overrides.

5. **Usage & Billing Pipeline**
   - Captures token usage and cost by tenant/project/model/provider.
   - Exports to billing/reporting.

6. **Reliability Layer**
   - Health checks, circuit breakers, retries with jitter.
   - Timeout budgets and fallback escalation.

7. **Observability Stack**
   - Metrics: p50/p95 latency, success rate, fallback rate, cost per 1K tokens.
   - Tracing across gateway → router → provider.
   - Structured logs with request IDs.

---

## 4) Routing Strategy Design

### Routing Inputs
- Request attributes: max_tokens, temperature, modality, tools/function-calling needs.
- Tenant policy: budget caps, preferred vendors, data residency constraints.
- Real-time health: recent error rates, latency, provider incidents.
- Model metadata: context window, quality score, cost per token, supported features.

### Decision Algorithm (Initial)
1. Filter candidates by capability and policy constraints.
2. Remove unhealthy routes by health threshold.
3. Rank remaining candidates with weighted score:
   - `score = w_quality*quality - w_cost*cost - w_latency*latency + w_reliability*health`
4. Attempt top candidate.
5. On failure class (429/5xx/timeout), try next fallback until budget exhausted.

### Future Enhancements
- Reinforcement learning / multi-armed bandits for adaptive routing.
- Prompt classification to route by workload type (code, reasoning, translation).
- Semantic caching for repeat requests.

---

## 5) API Design (MVP)

### Public Endpoints
- `POST /v1/chat/completions` (stream + non-stream)
- `GET /v1/models` (normalized model catalog)
- `GET /v1/usage` (tenant usage summaries)

### Admin Endpoints
- `POST /admin/providers`
- `POST /admin/models`
- `POST /admin/routing-policies`
- `POST /admin/tenants/{id}/overrides`

### Compatibility Goals
- OpenAI-compatible payload where possible.
- Preserve provider-native options under `provider_options`.

---

## 6) Data Model (High-Level)
- **tenants**: id, plan, limits, keys.
- **providers**: name, credentials_ref, regions, status.
- **models**: canonical_name, provider_model_name, context_window, features.
- **pricing**: input_cost, output_cost, currency, effective_date.
- **routing_policies**: weights, hard constraints, fallback_order.
- **requests**: request_id, tenant_id, route_decision, latency, status.
- **usage_events**: tokens_in, tokens_out, billed_amount.

---

## 7) Security & Compliance
- Encrypt provider credentials at rest (KMS-backed secrets).
- mTLS/service auth between internal services.
- PII redaction option in logs.
- Audit logs for policy changes and key actions.
- Data residency controls by tenant policy.

---

## 8) Milestones & Timeline (12 Weeks)

### Milestone 1 (Weeks 1–2): Foundation
- Finalize API contract + architecture decision records.
- Set up repo, CI/CD, infra environments.
- Implement gateway skeleton and auth.

### Milestone 2 (Weeks 3–5): Provider Integration
- Build adapter interface.
- Integrate 3 providers with non-streaming support.
- Add normalized error taxonomy.

### Milestone 3 (Weeks 6–7): Routing + Reliability
- Implement scoring router and fallback chain.
- Add retries, circuit breakers, timeout budgets.
- Introduce health checks and route suppression.

### Milestone 4 (Weeks 8–9): Observability + Usage
- Add request tracing/metrics dashboards.
- Build usage event pipeline and cost accounting.
- Add `/v1/usage` summaries.

### Milestone 5 (Weeks 10–11): Hardening
- Load tests, chaos/failure tests, rate-limit tests.
- Security review and secret handling validation.
- Backward compatibility and SDK smoke tests.

### Milestone 6 (Week 12): Launch Readiness
- Runbook + on-call playbooks.
- SLA/SLO definition.
- Gradual rollout (canary tenants) and post-launch monitoring.

---

## 9) Testing Strategy
- **Unit tests**: router scoring, policy filtering, adapter normalization.
- **Integration tests**: provider mocks + fallback paths.
- **Contract tests**: OpenAI-compatible schema compliance.
- **Load tests**: latency and throughput under mixed traffic.
- **Resilience tests**: provider outage simulations and retry storms.

Success criteria for MVP:
- p95 gateway latency overhead < 150ms (excluding provider time).
- >99.9% successful routed requests with fallback enabled.
- Accurate cost accounting within 1% of provider invoices.

---

## 10) Team & Ownership
- **Backend Platform**: gateway, router, adapters.
- **Infra/SRE**: deployments, observability, scaling, incident response.
- **Security**: key management and compliance controls.
- **Product/Data**: model catalog quality scoring, pricing updates.

---

## 11) Risks & Mitigations
- **Provider API drift** → Add adapter contract tests and versioned provider clients.
- **Cost spikes** → Enforce tenant budget ceilings + dynamic route throttling.
- **Latency regressions** → Real-time latency weighting + regional provider selection.
- **Noisy-neighbor tenants** → Isolated rate limits and priority queues.

---

## 12) Immediate Next Actions (First 10 Days)
1. Write RFC for unified API schema and route policy DSL.
2. Build minimal adapter for first provider and end-to-end call path.
3. Implement route scoring with static weights.
4. Add basic request logging + metrics.
5. Demo a failover scenario (primary timeout → secondary success).
