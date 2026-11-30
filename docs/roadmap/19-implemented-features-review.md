# Implemented Features Review — November 2026

> Comprehensive snapshot of everything built and shipped across the platform as of November 2026, including Teams, Platform Health Notes, and AI Chat integration.
> Sources: All service READMEs, source code exploration, and prior roadmap review documents.
> Supersedes document 16 (June 2026 final) as the authoritative current state.

---

## Platform Overview

**Services:** 6 core microservices + 3 frontend applications + 2 shared libraries
**Tech stack:** Java 25 / Spring Boot 4.2 · React 19 · TypeScript 6 · PostgreSQL 17 · RabbitMQ · MinIO · Redis
**Live demo:** [iqkv.site](https://iqkv.site) · Tenant app: [app.iqkv.site](https://app.iqkv.site) · Admin: [admin.iqkv.site](https://admin.iqkv.site) · API docs: [api.iqkv.site/swagger-ui.html](https://api.iqkv.site/swagger-ui.html)

---

## Changes Since Document 16 (June 2026)

The following features were added after document 16 was written:

| Feature                  | Service              | Detail                                                                   |
| ------------------------ | -------------------- | ------------------------------------------------------------------------ |
| Teams                    | IAM                  | Lightweight platform-scoped collaboration groups with invitation flow    |
| Platform Health Notes    | IAM                  | Operator-only internal note-pad for incidents and maintenance windows    |
| AI Chat service          | `foundation-ai-chat-service` | Spring AI 2.0 + Ollama LLM microservice (v0.5)                 |
| Addon system             | Tenant App + Admin   | Env-driven UI addon loader; first addons ship with AI Chat (v0.5)       |
| `team_ids` JWT claim     | IAM / Gateway        | Active team UUIDs embedded in platform-tenant access tokens              |

For services unchanged since document 16, see [16-implemented-features-review.md](16-implemented-features-review.md). The sections below document the new and changed areas only, plus a full IAM service snapshot.

---

## IAM Service (`foundation-iam-service`) — Full Snapshot

**Tech stack:** Java 25 / Spring Boot 4.2 · MyBatis 3.x · PostgreSQL 17 · Liquibase · RabbitMQ · JJWT 0.13 RS256 · ShedLock 7.x · Spring WebSocket/STOMP · MinIO S3 · Thymeleaf · Micrometer + Prometheus · Redis

### Authentication & Token Management

| Feature                    | Detail                                                                                                                                                            |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Self-service signup        | Creates user, adds as `MEMBER` to platform tenant; tenant creation separate via dedicated endpoint                                                                |
| Signup status polling      | `GET /auth/signup/status/{tenantKey}` polls until tenant `ACTIVE`                                                                                                 |
| Tenant-scoped sign-in      | `POST /auth/signin` + `X-Tenant-ID`; RS256 access (15 min) + refresh (7 day) token pair                                                                           |
| Platform admin sign-in     | Separate `POST /auth/admin/signin`; platform-scoped token (`tenant_id = null`)                                                                                    |
| Token exchange             | `POST /auth/exchange` — workspace switching without re-authentication                                                                                             |
| Magic link authentication  | `POST /auth/magic-link/initiate` + `/resend` + `/exchange` — passwordless sign-in; configurable TTL (default 15 min); rate-limited (3 per 15 min)                 |
| Token refresh              | `POST /auth/refresh` and `POST /auth/admin/refresh` — rotate both tokens                                                                                          |
| Single-session sign-out    | `POST /auth/signout` — adds JTI to Redis denylist                                                                                                                 |
| Global sign-out            | `POST /auth/signout-all` — sets `last_global_signout_at`; invalidates all sessions                                                                                |
| Token validation           | `POST /auth/validate` — gateway introspection; checks denylist + global signout                                                                                   |
| Tenant discovery           | `POST /users/tenants` — credential-gated (no JWT); returns all active memberships                                                                                 |
| JWKS endpoint              | `GET /.well-known/jwks.json` — public RSA key for downstream JWT validation                                                                                       |
| RS256 JWT claims           | `sub`, `user_id`, `email`, `first_name`, `last_name`, `tenant_id`, `authorities`, `email_verified`, `jti`, `plan_code`, `onboarding_completed`, `profile_completed` |
| `team_ids` JWT claim       | List of active team UUIDs (strings) embedded in platform-tenant access tokens; absent in company-tenant and admin tokens                                          |
| Two-layer token revocation | JTI denylist (per-signout) + `last_global_signout_at` (global signout); both checked in `JwtAuthenticationFilter` before every authenticated request              |

### OAuth2/OIDC Identity Federation

| Feature                            | Detail                                                                                                      |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Social providers                   | Google, GitHub, Microsoft; enabled via `OAUTH2_ENABLED_PROVIDERS`                                           |
| Tenant-scoped enterprise SSO       | Custom OIDC provider configuration per tenant; client secrets encrypted at rest (AES-256-GCM)               |
| Browser redirect flow              | `GET /auth/oauth2/authorize` + callback; signed state JWT + PKCE verifier in Redis                          |
| SPA code exchange                  | `POST /auth/oauth2/exchange` for SPA-based auth code exchange                                               |
| Account linking / unlinking        | Link additional providers; unlink with safeguard against removing last sign-in method                       |
| Admin remediation                  | `GET/DELETE /admin/oidc/users/{userId}/identities` — forced unmerge bypasses self-service safeguard          |
| Verified email auto-linking        | External identities with verified email auto-linked to existing internal user with same email               |

### Multi-Tenancy

| Feature                     | Detail                                                                                                         |
| --------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Multi-tenant mode           | Each signup creates a new tenant; user gets `TENANT_OWNER` authority                                           |
| Single-tenant mode          | Signup joins pre-provisioned default tenant (`platform`) with `MEMBER` authority; no new tenant creation       |
| Schema-per-tenant isolation | PostgreSQL `t_{tenantKey}` schemas; `MyBatisSchemaInterceptor` sets `search_path` per request                  |
| Tenant provisioning         | Async via RabbitMQ; `TenantProvisioningConsumer` runs Liquibase, sets `ACTIVE`, publishes `tenant.provisioned` |
| Tenant lifecycle            | `PROVISIONING → ACTIVE ↔ SUSPENDED → DELETED`; `PROVISIONING_FAILED` with retry                                |
| Stuck tenant reaper         | ShedLock-guarded every 5 min; marks stuck `PROVISIONING` tenants as `PROVISIONING_FAILED`                      |
| Platform tenant             | Fixed `platform` key/schema; every user is auto-added as `MEMBER` in all modes                                 |
| Rollout mode validation     | `ROLLOUT_MODE` validated at startup; published via `/actuator/info` for cross-service consistency              |

### Teams (new in v0.6)

| Feature                 | Detail                                                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Team CRUD               | `POST/GET /teams`; `GET/PATCH /teams/{teamId}`; caller auto-added as `OWNER` on create                                                                       |
| Member management       | `GET/PATCH/DELETE /teams/{teamId}/members/{userId}`; last-`OWNER` guard enforced; `ADMIN` cannot promote to `OWNER`                                           |
| Invitation flow         | `POST/GET/DELETE /teams/{teamId}/invitations`; `GET /team-invitations/{token}` (public preview); `POST /team-invitations/{token}/accept` (JWT, email must match) |
| Invitation reaper       | ShedLock-guarded job marks stale `PENDING` invitations as `EXPIRED`; one `PENDING` invite per `(team, email)` by partial unique index                         |
| `team_ids` JWT claim    | Active team UUIDs embedded in platform-tenant access tokens at issuance; downstream services filter team-scoped data without a cross-service call             |
| Roles                   | `OWNER` (full control, last-owner protected) · `ADMIN` (manage members, invitations) · `MEMBER` (read)                                                       |
| Status                  | `ACTIVE` / `ARCHIVED`; status transitions gated to `OWNER` or `ADMIN`                                                                                        |

### Platform Health Notes (new in v0.6)

| Feature         | Detail                                                                                                                      |
| --------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Storage         | `public.platform_health_notes` table; operator-only, never surfaced to tenants                                              |
| CRUD API        | `GET/POST/PUT/PATCH/DELETE /admin/platform-notes` (`PLATFORM_ADMIN` only)                                                   |
| List/count      | Paginated with filters: free-text `search`, `severity` (`INFO`/`WARNING`/`CRITICAL`), `status` (`OPEN`/`RESOLVED`/`ARCHIVED`) |
| Sort            | By `title`, `severity`, `status`, `createdAt`, `updatedAt`; default `createdAt desc`                                        |
| Status lifecycle | `OPEN` → `RESOLVED` or `ARCHIVED`; `ARCHIVED` preferred over delete for audit retention                                    |
| UI backend      | Serves as the reference backend for the `platform-health-notes` Platform Admin addon                                        |

### User Management, Notifications, Announcements, Member Management, Platform Admin APIs, Security

Unchanged since document 16. See [16-implemented-features-review.md](16-implemented-features-review.md) for the full detail tables.

---

## AI Chat Service (`foundation-ai-chat-service`) — New in v0.5

See [18-implemented-ai-chat-integration.md](18-implemented-ai-chat-integration.md) for the full implementation summary.

**Tech stack:** Java 25 / Spring Boot 4.2 · MyBatis 3.x · PostgreSQL 17 · Liquibase · Spring AI 2.0 · Ollama · Micrometer + Prometheus

| Capability          | Detail                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------- |
| Spring AI 2.0       | `ChatClient` with per-request `OllamaChatOptions`; default model `llama3.1:8b`                       |
| Session persistence | `chat_sessions` + `chat_messages` in PostgreSQL system schema; FK cascade delete on messages         |
| JWT resource server | Validates IAM RS256 tokens via JWKS                                                                  |
| User APIs           | `POST /chat`, `GET /chat/sessions`, `GET /chat/sessions/{id}/messages`, `DELETE /chat/sessions/{id}` |
| Admin API           | `GET /admin/sessions` — cross-user session list (`PLATFORM_ADMIN` only)                              |
| Error mapping       | `NonTransientAiException` → HTTP 502 `ProblemDetail`                                                 |

### Gateway Changes (v0.5)

| Route       | Path                      | Timeout |
| ----------- | ------------------------- | ------- |
| `aichat-api`| `/api/v1/aichat/**` → AI Chat service | 180 s   |

---

## UI Addon System — New in v0.5

See [17-implemented-addon-system-for-feature-inclusion-exclusion.md](17-implemented-addon-system-for-feature-inclusion-exclusion.md) for the full detail.

Env-driven `VITE_ENABLED_UI_ADDONS` controls which addons load. Addon initialization runs in `main.tsx` before `root.render()` to avoid navigation extension race conditions. First shipped addons:

| Addon id                    | App            | Route                              |
| --------------------------- | -------------- | ---------------------------------- |
| `platform-ai-chat`          | Tenant App     | `/addons/platform-ai-chat`         |
| `platform-ai-chat-sessions` | Platform Admin | `/admin/addons/ai-chat-sessions`   |

---

## Services Unchanged Since Document 16

- Gateway (`foundation-gateway-service`) — only `aichat-api` route added; see above
- Billing (`foundation-billing-service`)
- Audit (`foundation-audit-service`)
- CMS (`foundation-cms-service`)
- Shared libraries (`foundation-tenancy`, `foundation-entitlement-plan-resolver-mvc`)
- Tenant App (`foundation-ui-app`) — addon system + AI Chat addon added
- Platform Admin (`foundation-ui-platform-admin`) — addon system + AI Chat sessions addon added
- SaaS Landing Kit (`foundation-ui-saas-landing-kit`)
- Documentation Website (`foundation-docs-website`)

For full detail on all these, see [16-implemented-features-review.md](16-implemented-features-review.md).
