# Roadmap

## v0.1 — Demo Release (completed)

Goal: all four components running on a public demo host with enough UI to evaluate the platform.

**Services**

- [x] IAM — registration, login, JWT RS256, tenant lifecycle, RBAC, email verification, password reset, brute-force lockout, token revocation, JWKS endpoint
- [x] IAM — platform rollout mode config (`platform.rolloutMode: MULTI_TENANT | SINGLE_TENANT`); single-tenant provisions default tenant at startup via bootstrap strategy
- [x] API Gateway — JWT validation, tenant resolution, routing
- [x] Billing — Stripe integration, webhook handling, lifecycle events, email notifications, plan catalog, multi-mode support
- [x] UI — React + Mantine, deployed as static build behind the Gateway

**UI screens required for demo**

- [x] Sign up / login / password reset
- [x] Dashboard (workspace overview, welcome message, member counts)
- [x] Team management (list members, view pending invitations)
- [x] Profile & Security (update profile, change password)
- [x] Invitation flow (send, list, revoke, accept)

**Infrastructure**

- [x] Helm chart per service with env-specific value files (local / sit / uat / prd)
- [x] Docker Compose for local dev (PostgreSQL, RabbitMQ, MailHog)
- [x] Drone CI/CD pipelines per service (verify → publish → deploy → promote)
- [x] Demo environment deployed and publicly accessible: [www.iqkv.site](https://www.iqkv.site)

---

## v0.2 — Administration, Self-Service & Observability (completed)

Goal: Platform administrators have full management tooling; tenants have billing self-service; platform has centralized audit trail.

**Platform Administration (`PLATFORM_ADMIN`)**

- [x] User management (list, view detail, edit, force-set password)
- [x] Organization management (list, view detail with Overview / Members / Billing / Subscriptions / Refunds tabs, edit metadata)
- [x] Invitation management (cross-tenant list, propose, revoke)
- [x] Plan catalog management — read-only UI (plans are config-driven via YAML + deployment; create/edit removed)
- [x] Subscription management — global read-only list + detail view
- [x] Refunds — global refund list and detail views
- [x] Announcements — create, edit, publish, delete with multi-lingual translation support; async fan-out to all users
- [x] Audit service — centralized event-driven audit trail (`foundation-audit-service`) with `foundation-audit-spi`, JSONB storage, `PLATFORM_ADMIN`-restricted search API
- [x] Audit context propagation — Gateway injects `X-Audit-IP` / `X-Audit-UA`; domain services enrich outbound events via shared `MessagingService`
- [x] Global audit log view in Platform Admin UI
- [x] In-app notifications with real-time WebSocket push; notification bell UI

**Tenant Self-Service**

- [x] Billing portal integration (Stripe Customer Portal session)
- [x] Subscription management (view active subscription, plan catalog, billing info)
- [x] Refunds list in tenant billing UI
- [x] Tenant/workspace settings (organization metadata editing)
- [x] In-app notifications with real-time WebSocket push; notification bell UI

**IAM Enhancements**

- [x] Token exchange (`POST /auth/exchange`) — tenant switching without re-authentication
- [x] Avatar uploads — two-phase presigned S3/MinIO flow; old avatars auto-deleted
- [x] Site-wide announcements — multi-lingual, async fan-out in batches of 1000
- [x] Magic link authentication — passwordless sign-in (`/auth/magic-link/initiate`, `/resend`, `/exchange`); configurable TTL; rate-limited
- [x] Member management enhancements — ban/unban within tenant, authority editing, ownership transfer with last-owner guardrails

**Localization & DX**

- [x] Runtime configuration injection (override `VITE_*` without rebuild)
- [x] Architecture enforcement (FSD boundary tests)
- [x] SaaS landing kit (`foundation-ui-saas-landing-kit`) — Astro + React + Tailwind CSS + shadcn/ui; static pages, auth-aware nav, React islands

---

## v0.3 — Plan Feature Access Control & Internationalization (completed)

Goal: Implement fine-grained plan-based feature access control and add internationalization support.

**Plan Feature Access Control**

- [x] YAML-based plan configuration as single source of truth
- [x] In-memory PlanFeatureRegistry for zero hot-path database calls
- [x] JWT plan_code claim propagation
- [x] Gateway X-Plan-Code header sanitization and propagation
- [x] PlanResolver with 10-minute refresh cycle
- [x] RequiresPlanFeatureFilterFactory for route-level enforcement
- [x] maxUsers quota enforcement (invitation acceptance, signup)
- [x] User entitlements endpoint (`GET /api/v1/billing/entitlements/me`)
- [x] Internal plans endpoint (`GET /api/v1/billing/internal/plans`)
- [x] PlanFeatureGuard and PlanFeatureNotAvailableException
- [x] Subscription event handling with planCode propagation

**Internationalization**

- [x] Multi-lingual i18n: English (en-US), Bulgarian (bg-BG), German (de-DE), French (fr-FR) translations added
- [x] Locale seed data for multi-lingual support
- [x] Announcements with multi-lingual translation support

**CMS Service**

- [x] Static page management with draft/published status
- [x] Multi-language support with en-US fallback
- [x] Hierarchical content structure with parent-child pages
- [x] SEO-friendly metadata (title, description, Open Graph tags, canonical URLs)
- [x] Tenant isolation with schema-per-tenant PostgreSQL architecture
- [x] Event-driven content lifecycle publishing to RabbitMQ
- [x] Public read-only API for published pages
- [x] Platform admin CRUD API for content management
- [x] Observability with Prometheus metrics and health checks

**Per-Seat Pricing**

- [x] `PricingModel` enum (`FLAT` / `PER_SEAT`) — new type in billing-service `plan` package
- [x] `StripeProductSchema` — optional `pricingModel` field; `effectivePricingModel()` defaults to `FLAT` (backward compatible)
- [x] `Plan` entity — `pricingModel` field; Liquibase migration adds `pricing_model VARCHAR(16) NOT NULL DEFAULT 'FLAT'` to `plan_catalog`
- [x] `PlanMapper` — `pricing_model` in all SELECT / INSERT / UPDATE statements
- [x] `BillingSeedRunner` — persists `pricingModel` from YAML at startup
- [x] `PlanFeatureRegistry` — `pricingModelForPlan()` O(1) lookup; `PlanCatalogEntry` bundles features + pricingModel; `allEntries()` for internal API
- [x] `SubscriptionService` — `resolveEffectiveQuantity` (FLAT → always 1; PER_SEAT → caller value ≥ 1) + `validateSeatCount` (throws `SeatLimitExceededException` HTTP 422 when seats > maxUsers)
- [x] `SubscriptionService.adjustSeats` — dedicated seat-change operation with proration; rejects non-PER_SEAT plans
- [x] `PATCH /api/v1/billing/subscriptions/{tenantKey}/{subscriptionId}/seats` — REST endpoint; 204 No Content; TENANT_OWNER or ADMIN authority
- [x] `SubscriptionEvent` — `seatCount` field (nullable Long); old publisher overloads deprecated; downstream consumers receive seatCount for PER_SEAT plans
- [x] Internal and public plans API — `pricingModel` exposed in both response DTOs
- [x] `foundation-iam-service` — `PlanEntitlement` updated with `pricingModel` component, `isPerSeat()` helper, `has()` method; `PlanFeatureGuard` delegates to `features.has()`
- [x] `foundation-cms-service` and `foundation-microservice-project-layout` — `PlanEntitlement` updated with `pricingModel` component and `isPerSeat()` helper
- [x] `foundation-ui-app` — `PricingModel` union type; `pricingModel` on Plan and PlanEntitlement interfaces; plan card renders `/ seat / {period}` label for PER_SEAT plans

**Other Enhancements**

- [x] Spring Boot 4.2 upgrade across all services
- [x] Common Spring Web exception handlers
- [x] Tenant user stats endpoints (platform admin, owner/admin dashboard)
- [x] Advanced analytics plan feature gate
- [x] Audit of refund and subscription lifecycle events
- [x] Improved Stripe integration (plan codes, product retrieval/updates)
- [x] Personal workspace always accessible
- [x] Avatar presigned URL public endpoint rewrite
- [x] Skip tenant extraction for locales, announcements, /api-docs, /actuator, and WebSocket paths
- [x] Tenant App: plan-based feature access control integration, billing entitlements API, personal workspace handling, dark sidebar layout, demo credentials hint, E2E test refactoring and data-testid attributes
- [x] Platform Admin: read-only plan catalog UI, member signup trend chart, unified forms with Mantine Form + Zod, enterprise theme, dashboard widgets (subscription breakdown, audit feed, org health), E2E test refactoring and data-testid attributes, manage-platform-authority feature
- [x] SaaS Landing Kit: plan selector component, fetch plans from API, theme alignment with platform-admin, link to user documentation
- [x] Trial period support: added `trialPeriodDays` to plan catalog, Stripe checkout uses plan's trial, `isInTrial` and `trialDaysLeft` in subscription responses, UI shows trial badges and status

---

## Post-v0.3 — Scaling & Advanced Features

Items deferred until the core platform is fully manageable:

- Platform Admin UI — system health dashboard, background job monitoring
- Platform Admin UI — advanced dashboard metrics (MRR/ARR, growth charts, trends)
- Platform Admin UI — remaining subscription lifecycle mutations (change plan, apply discount) from admin UI
- Platform Admin UI — impersonation
- Tenant App — additional locales (RU, IT; infrastructure already in place)
- SSO / SAML adapter (extension, not core)
- Rate limiting (per-tenant and per-user, at Gateway)
- Tenant resolution by subdomain
- Usage-based metered billing (`METERED` pricing model; per-seat flat pricing is complete) — see [Resource Consumption Metering proposal](20-proposal-resource-consumption-metering.md)
- [x] IAM per-seat enforcement — enforce purchased `seatCount` (not just plan `maxUsers`) at invite-accept and signup; added `purchased_seat_count` column on tenants, updated `SubscriptionEvent` and `SubscriptionEventConsumer` to propagate and cache `seatCount` alongside `planCode`
- Multi-region support
- Managed hosting offering

---

## v0.4 — Identity Federation, Enterprise SSO & Multi-Gateway Billing (COMPLETED)

Goal: deliver enterprise-ready identity federation and tenant-scoped SSO while keeping the platform's downstream trust model unchanged, and in parallel make the billing gateway selectable at configuration time. OAuth2/OIDC and tenant SSO are the strategic goal for this release; Lemon Squeezy is the simpler parallel billing track.

### Phase 1 — Stripe Leakage Fixes (no new features)

- [x] Add `LEMON_SQUEEZY` to `GatewayType` enum
- [x] Create `@ConditionalOnGateway` meta-annotation + `GatewayCondition`
- [x] Annotate `StripeGatewayAdapter` and `StripeWebhookRestResource` with `@ConditionalOnGateway(STRIPE)`
- [x] Rename `StripeProductSchema` → `ProductSchema`; add `externalVariantId` field
- [x] Flatten `BillingConfigurationProperties` plan catalog path: `iqkv.billing.stripe.schema.products` → `iqkv.billing.plan-catalog.products`
- [x] Update `application.yml`: rename plan catalog key, add `iqkv.lemon-squeezy.*` config block, update `payment.gateway.type` comment
- [x] Add Javadoc LS behaviour notes to each `PaymentGatewayPort` method

### Phase 2 — Lemon Squeezy Configuration

- [x] Create `LemonSqueezyConfigurationProperties` (`@ConditionalOnGateway(LEMON_SQUEEZY)`)
- [x] Register `RestClient` bean for LS API (`https://api.lemonsqueezy.com/v1/`) with `Authorization: Bearer` and JSON:API content-type headers

### Phase 3 — Lemon Squeezy Adapter Implementation

- [x] `LemonSqueezyGatewayAdapter` — implement all 11 `PaymentGatewayPort` methods:
  - `createCustomer` → POST `/v1/customers`
  - `createCheckoutSession` → POST `/v1/checkouts`; `priceId` maps to variant ID; `trialPeriodDays` → `trial_ends_at`
  - `updateSubscription` → PATCH `/v1/subscriptions/{id}` with `variant_id` and/or `quantity`
  - `cancelSubscription` → PATCH `cancelled: true` (at period end) or DELETE (immediate)
  - `pauseSubscription` → PATCH `pause: {mode: "void"}`
  - `reactivateSubscription` → PATCH `pause: null`
  - `createRefund` → POST `/v1/refunds` against LS Order ID
  - `syncProduct` → read-only GET `/v1/variants/{id}` verification; warn if `externalVariantId` blank
  - `verifyAndParseWebhookEvent` → HMAC-SHA256 of raw body; compare to `X-Signature` header
  - `createPortalSession` → POST `/v1/customer-portal-sessions`
- [x] LS webhook event mapping — `meta.event_name` → `GatewayWebhookEvent` sealed subtypes (see [proposal](14-proposal-lemon-squeezy-support.md) §3.3 for full mapping table)
- [x] `LemonSqueezyWebhookRestResource` — `POST /api/v1/billing/webhooks/lemon-squeezy`; register path as `permitAll()` in `SecurityConfig`

### Phase 4 — Schema Hardening

- [x] `billing_settings.gateway_type VARCHAR(32) DEFAULT 'STRIPE'` (Liquibase)
- [x] `subscriptions.gateway_type VARCHAR(32) DEFAULT 'STRIPE'` (Liquibase)
- [x] `subscriptions.external_order_id VARCHAR(255)` — LS Order ID for refunds (Liquibase)
- [x] `plan_catalog.gateway_type VARCHAR(32) DEFAULT 'STRIPE'` (Liquibase)

### Phase 5 — Application Layer Hardening

- [x] Add `gatewayType()` to `GatewayWebhookEvent` sealed interface; populate in both adapters; write to `subscriptions.gateway_type` in `WebhookProcessingService`
- [x] Add `externalOrderId` to `GatewayInvoiceEvent`; write to `subscriptions.external_order_id` on `invoice.payment_succeeded`
- [x] Harden `BillingSeedRunner` for LS: conditional update only when IDs change; startup warning when `externalVariantId` blank for LS plans
- [x] `ProductSchema.externalVariantId` — `BillingSeedRunner` writes to `plan_catalog.external_price_id` before calling `syncProduct`
- [x] LS email validation — `createCustomer` throws `PaymentGatewayException` early when email null (LS requires email; Stripe does not)

### Phase 6 — Tests

- [x] Unit tests for `LemonSqueezyGatewayAdapter` per method (mock `RestClient`)
- [x] ArchUnit rule: no LS or Stripe types referenced outside their respective adapter packages
- [x] Integration test: full webhook round-trip for LS event types

### Platform Hardening (v0.4 secondary)

- [x] Platform Admin UI — subscription lifecycle mutations: cancel, pause, reactivate, update quantity
- [ ] Platform Admin UI — subscription lifecycle mutations: change plan, apply discount
- [ ] Platform Admin UI — advanced dashboard metrics (MRR/ARR, growth charts, trends)
- [x] IAM per-seat enforcement — enforce purchased `seatCount` at invite-accept and signup; `purchased_seat_count` column on tenants; `SubscriptionEventConsumer` caches `seatCount` alongside `planCode`
- [ ] Additional locales — RU, IT (infrastructure already in place)

---

### Identity Federation & Enterprise SSO

Goal: add modern external identity support without changing the downstream trust model. IAM continues brokering identity and issuing the platform's existing RS256 JWTs; Gateway, Billing, Audit, CMS, and future services continue trusting IAM-issued tokens only.

**IAM / Gateway**

- [x] OAuth2 / OIDC social login for Google, GitHub, and Microsoft
- [x] Tenant-scoped enterprise SSO via custom OIDC provider configuration
- [x] Redis-backed state / PKCE verifier store for browser-based auth flows
- [x] Account linking / unlinking for existing users
- [x] Admin remediation endpoints for linked identity listing and forced unmerge
- [x] Gateway public-path support and tenant-extraction exclusions for `/api/v1/iam/auth/oauth2/**`
- [x] Helm chart / Drone CI wiring for Redis, OIDC encryption key, and provider secrets

**Tenant App / Platform Admin UI**

- [x] Tenant App — social sign-in buttons, OAuth callback handling, connected accounts UI
- [x] Tenant App — enterprise SSO entry point (`oidc:{tenantKey}`) and TENANT_OWNER SSO config panel
- [x] Platform Admin UI — user-detail OIDC identities tab with forced unmerge action
- [x] Platform Admin UI — platform authority grant / revoke tab on user detail

**Still Open**

- [ ] JWK-backed `id_token` validation hardening beyond current nonce / claim checks
- [ ] Focused automated tests for OIDC state handling, provisioning, and authorization flows
- [ ] Admin audit-history endpoints for identity-link / unmerge operations

---

## v0.5 — AI Chat Integration (COMPLETED)

Goal: ship a production-shaped LLM microservice (Spring AI 2.0 + Ollama) with session persistence, gateway routing suited to inference latency, and UI addons for tenant chat plus platform-admin oversight. See [proposal](18-proposal-ai-chat-integration.md) and [implementation summary](18-implemented-ai-chat-integration.md).

**Backend**

- [x] `foundation-ai-chat-service` — Spring AI 2.0 + Ollama (`llama3.1:8b` default)
- [x] Chat session + message persistence in PostgreSQL system schema (`chat_sessions`, `chat_messages`, FK cascade delete)
- [x] JWKS JWT resource server; tenant context per request
- [x] Prompt engineering via `iqkv.ai.*` / env (`AI_SYSTEM_PROMPT`, `AI_MAX_INPUT_CHARS`, `AI_MAX_OUTPUT_TOKENS`, `AI_TEMPERATURE`)
- [x] User APIs: send message, list sessions, message history, delete session (`/api/v1/aichat/**`)
- [x] Admin API: cross-user session list (`PLATFORM_ADMIN`)
- [x] LLM failure mapping → HTTP 502 `ProblemDetail`
- [x] Gateway route `aichat-api` with 180s response timeout; OpenAPI aggregation; public `/ping` + `/api-docs`
- [x] Helm chart + Drone CI wiring for AI Chat service

**UI**

- [x] Tenant App addon `platform-ai-chat` — conversational UI at `/addons/platform-ai-chat`
- [x] Platform Admin addon `platform-ai-chat-sessions` — read-only global session oversight at `/admin/addons/ai-chat-sessions`

**Still Open / Deferred**

- [ ] Streaming responses, RAG / tools / agents
- [ ] Tenant-schema isolation for chat history
- [ ] Plan-feature gating for AI Chat
- [ ] Admin session mutations; audit events per chat turn

---

## v0.6 — Teams & Platform Health Notes (COMPLETED)

Goal: add lightweight team collaboration within the platform workspace and give operators an internal note-pad for incident and maintenance tracking.

### Teams

- [x] `public.teams` + `team_members` + `team_invitations` schema (system-level tables, not tenant-scoped)
- [x] Team CRUD — `POST/GET/PATCH /api/v1/teams` and `GET/PATCH /api/v1/teams/{teamId}`
- [x] Team member management — `GET/PATCH/DELETE /api/v1/teams/{teamId}/members/{userId}`; last-`OWNER` guard enforced
- [x] Team invitation flow — `POST/GET/DELETE /api/v1/teams/{teamId}/invitations`; `GET/POST /api/v1/team-invitations/{token}/accept`; ShedLock-guarded reaper marks stale tokens `EXPIRED`
- [x] `team_ids` JWT claim — access tokens issued for the `platform` tenant embed active team UUIDs; downstream services (e.g. CMS, catalog) use this for team-scoped visibility without a cross-service call
- [x] One `PENDING` invite per `(team, email)` enforced by partial unique index
- [x] Roles: `OWNER` (full control, last-owner protected) · `ADMIN` (manage members and invitations) · `MEMBER` (read access)
- [x] `ADMIN` cannot promote to `OWNER`; promotes to `MEMBER` or `ADMIN` only

### Platform Health Notes

- [x] `public.platform_health_notes` table (system-level, operator-only — never tenant-visible)
- [x] CRUD API — `GET/POST/PUT/PATCH/DELETE /api/v1/iam/admin/platform-notes` (`PLATFORM_ADMIN` only)
- [x] Count and paginated list with filters: free-text search, `severity` (`INFO`/`WARNING`/`CRITICAL`), `status` (`OPEN`/`RESOLVED`/`ARCHIVED`)
- [x] Status lifecycle: `OPEN` → `RESOLVED` or `ARCHIVED`; `ARCHIVED` preferred over delete for audit retention
- [x] Sort by `title`, `severity`, `status`, `createdAt`, `updatedAt`
- [x] Serves as the reference backend for the `platform-health-notes` Platform Admin UI addon
