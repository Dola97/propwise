# Seniority Level Evaluation: Propwise

**Verdict: Solid Mid-Level — not senior**

---

## What's Done Well (Mid-to-Senior Traits)

| Area | Evidence |
|---|---|
| **Clean architecture** | Monorepo with `pnpm workspaces`, clear `packages/backend` and `packages/frontend` separation. NestJS module structure is well-organized (`modules/`, `infra/`, `common/`). |
| **DTO / Mapper pattern** | Proper DTOs (`CreateCustomerDto`, `QueryCustomersDto`), a dedicated mapper (`customer.mapper.ts`), and distinct public vs. internal response types (`CustomerPublicDto`, `CustomerInternalDto`). Good layering. |
| **Input validation** | Backend uses `class-validator` with `whitelist: true` and `forbidNonWhitelisted: true` globally. Frontend uses `zod` + `react-hook-form`. Dual validation is a strong practice. |
| **Env validation** | `env.validation.ts` validates all env vars at startup with `class-validator`. App fails fast if misconfigured. |
| **Sensitive field protection** | `sanitizeForPublicWrite()` strips `national_id`/`internal_notes` from non-internal requests. The mapper also controls what fields are exposed in responses. Socket payloads are always public-safe. |
| **Caching layer** | Versioned cache keys in Redis with TTL, version-bump invalidation strategy, and separate internal/public cache keys. The self-documented comment about the non-atomic read-write tradeoff is honest engineering. |
| **Real-time events** | Socket.IO integration with proper cleanup (`socket.off` in `useEffect` return), event-driven cache invalidation on the frontend. |
| **No `any` types** | Zero `any` usage across the entire codebase. |
| **No debug artifacts** | No `console.log`, `TODO`, `FIXME`, or `HACK` comments. Clean codebase. |
| **Query builder** | Uses TypeORM QueryBuilder with parameterized queries (no SQL injection risk). Comment about offset vs. cursor pagination for deep pages shows awareness. |
| **Soft deletes** | Uses TypeORM's `@DeleteDateColumn` + `softRemove`. Data is never permanently lost on delete. |
| **Modern stack choices** | Next.js 16 App Router with SSR prefetch, React 19, TanStack Query, Zod 4, NestJS 11 — all current-generation tools used idiomatically. |

---

## What's Missing for Senior Level

### 1. Testing (Critical Gap)

**Current state:** 1 boilerplate unit test (`app.controller.spec.ts` — the NestJS scaffold default that tests `"Hello World!"`) and 1 boilerplate e2e test. Zero tests for actual business logic.

**Senior expectation:** Comprehensive unit tests for services and mappers, integration tests for API endpoints with test database, and at least smoke-level frontend component tests. A senior engineer treats tests as non-negotiable, especially for a service handling sensitive data.

### 2. Authentication / Authorization (Critical Gap)

**Current state:** The `InternalAccessGuard` reads `x-internal: true` from the request header and sets a boolean. Anyone can send this header — there is no real authentication.

**Senior expectation:** Real auth (JWT, session tokens, API keys), proper RBAC, or at least a signed/encrypted internal token. A senior would never ship a "trust the client header" approach for protecting sensitive data like national IDs.

### 3. Logging / Observability (Significant Gap)

**Current state:** Only the WebSocket gateway has a `Logger`. The entire service layer — where all business logic lives — has no logging. No request tracing, no correlation IDs, no metrics, no health check endpoint.

**Senior expectation:** Structured logging (Winston/Pino) on all service operations, request ID propagation, health check endpoints, and at minimum basic metrics. In production, you cannot debug what you cannot observe.

### 4. Error Handling Depth (Moderate Gap)

**Current state:** Backend uses NestJS built-in exceptions (`NotFoundException`, `ConflictException`). No global exception filter, no structured error logging, no request-level error context.

**Senior expectation:** Custom exception filters, structured error responses with correlation IDs, proper error logging with context, and graceful handling of database constraint violations.

### 5. CI/CD Pipeline (Significant Gap)

**Current state:** No CI/CD pipeline — no `.github/workflows/`, no Dockerfile for the application, no automated quality gates.

**Senior expectation:** At minimum: lint, typecheck, and test in CI. A production Dockerfile. Ideally: automated deployments, environment promotion, and branch protection rules.

### 6. Potential Column Injection

**Current state:** In `customers.service.ts:104`, the sort column is interpolated directly into the query builder:
```typescript
qb.orderBy(`customer.${sortBy}`, sortOrder);
```
While the DTO has an enum validating `sortBy`, the service doesn't enforce the allowlist — if validation is bypassed or misconfigured, arbitrary column names could be injected.

**Senior expectation:** Validate the sort column against an explicit allowlist in the service layer itself, not solely relying on DTO validation. Defense in depth.

### 7. Race Conditions

**Current state:**
- Cache version increment is documented as non-atomic (`getVersion()` then `setVersion(current + 1)`) but not fixed.
- The `create` method checks email uniqueness with `findOne` then `save` — classic TOCTOU race condition.

**Senior expectation:** Use Redis `INCR` for atomic version bumps. Rely on the database unique constraint as the primary guard for email uniqueness, and handle the DB constraint violation error gracefully — not the check-then-write pattern alone.

### 8. Configuration Duplication

**Current state:** CORS origin is read from `process.env` in both `main.ts` and `realtime.gateway.ts` independently, with duplicated fallback values.

**Senior expectation:** Centralized config via NestJS `ConfigService` everywhere. No scattered `process.env` reads outside of the config layer.

### 9. API Versioning

**Current state:** No API prefix. Endpoints are at `/customers` directly.

**Senior expectation:** Versioned API prefix (`/api/v1/customers`) for production services to allow non-breaking evolution.

### 10. Rate Limiting

**Current state:** No rate limiting on any endpoint. The bulk delete endpoint accepts an unbounded array of IDs.

**Senior expectation:** At least basic rate limiting on write endpoints. Bounded input arrays.

### 11. Git Hygiene

**Current state:** 7 total commits with messages like `"fix"`, `"fix: fix some potential issues and add to readme"`.

**Senior expectation:** Atomic, well-described commits with clear scope. Feature branches, PR-based workflow, conventional commit messages.

### 12. Frontend Code Reuse

**Current state:** CSS class strings for form field error styling are duplicated ~6 times across the `CustomerForm` component.

**Senior expectation:** Extract common form field components or at least shared utility class strings to reduce duplication.

---

## Summary Scorecard

| Dimension | Rating | Notes |
|---|---|---|
| Architecture & Structure | Good | Clean monorepo, proper module separation |
| Type Safety | Good | No `any`, proper interfaces, type guards |
| Input Validation | Good | Dual-layer (backend + frontend) |
| Testing | Poor | Effectively zero meaningful tests |
| Security / Auth | Poor | Header-based trust model, no real auth |
| Observability | Poor | Near-zero logging in business logic |
| Error Handling | Adequate | Built-in NestJS exceptions, missing depth |
| Caching | Good | Thoughtful versioned strategy with known tradeoffs |
| Real-Time | Good | Clean Socket.IO integration with proper cleanup |
| CI/CD | Absent | No pipeline, no Dockerfile |
| Git Practices | Below Average | Vague commit messages, no PR workflow |
| Documentation | Good | Comprehensive README with trade-off analysis |

---

## Bottom Line

This is a **well-structured mid-level project**. The code is clean, organized, and shows awareness of good patterns — DTOs, mappers, caching, real-time updates, validation. The README is notably thorough.

However, it falls short of senior level primarily due to:

1. **Near-zero test coverage** — the single biggest gap
2. **No real authentication** — the internal access model is security theater
3. **No observability** — no logging, no monitoring, no health checks
4. **No CI/CD** — no automated quality gates

A senior engineer's code is distinguished less by architecture choices (which are decent here) and more by **production-readiness**: tests, security, observability, and operational maturity. This project has the skeleton of senior work but lacks the muscle and skin.
