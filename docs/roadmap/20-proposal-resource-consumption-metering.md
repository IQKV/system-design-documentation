# Proposal: Resource Consumption Metering

## Objective

Add a **domain-agnostic platform primitive** that records how much of a resource a subject
(tenant or user) has consumed, so the platform can build dashboards, graphs, gates and reports on
top of it — and, later, bill for it.

The layer must:

- Know nothing about any specific domain. It stores _labeled, typed values_ against a _metric key_
  and a _subject_ — never "catalog", "blog" or "venues".
- Accept contributions from any microservice (catalog, blog, cms, webstore, ai-chat, …) through one
  neutral contract.
- Serve four read consumers from the same truth: **UI dashboards/graphs**, **quota/feature gates**,
  **reports**, and — optionally and last — **billing meters**.
- Keep **billing decoupled from domain services**: domain services report to this layer; billing and
  the UI read from it. No domain service ever calls billing, and billing knows no domain.

Non-goal for this proposal: changing the current gateway/plan catalog. `METERED` billing reporting
is a _downstream consumer_ of this layer, not its definition.

## Background — what exists today

| Building block                | Where                                                                                                                                                   | What's missing                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Metered pricing _scaffolding_ | `PlanMeteringConfig` (`metricName`, `aggregationType` SUM/LAST/MAX/PER_SEAT, `externalMeterId`), `ReportUsageCommand`, `PaymentGatewayPort.reportUsage` | It is a **sink with no source**. Recorded as deferred (`METERED`).                                                   |
| Static quotas                 | `PlanEntitlement` (`maxUsers`, `maxProjects`) + `PlanFeatureRegistry`, enforced at write time in IAM                                                    | Enforces _limits_ (`maxUsers`/`maxProjects` only), never measures _consumption_, and has no typed metered allowance. |
| Event bus                     | `iqkv.events` topic exchange                                                                                                                            | —                                                                                                                    |
| Domain usage signal           | `VenueAssetUploadedEvent` (catalog, `AFTER_COMMIT`, carries `tenantKey`); venue assets persist `size_bytes`                                             | Only one publisher; no delete/level events; nobody aggregates.                                                       |
| Passive-consumer precedent    | `foundation-audit-service` — owns its DB, binds `iqkv.events`, zero domain changes                                                                      | Pattern to copy.                                                                                                     |
| Subject resolution            | `MultiTenantSubscriptionSubjectResolver` (billing) — TENANT vs USER scoping                                                                             | Reuse for subjects.                                                                                                  |
| Upload path                   | Presigned client → MinIO/S3; the app is **not** in the data path                                                                                        | Bytes must come from the asset record or a storage listing.                                                          |

**The gap:** the platform has no store of "how much each subject has consumed", no reconciliation,
and no neutral way for a domain to contribute a metric.

## Design principles

1. **Domain-agnostic core.** The store knows `subject`, `metric`, `unit`, `kind` — nothing else.
2. **Registered, not free-form.** Producers declare a _metric definition_ once; values are pushed
   against it. Generic enough for any service, typed enough for stable UI schemas and reliable gates.
3. **Generic subjects.** `(subject_type ∈ TENANT|USER, subject_key)`, resolved the same way the
   billing subject resolver already does.
4. **Push in, pull out.** Domain services push usage; the UI / gates / billing pull.
5. **Hybrid capture.** Counters/deltas are event-sourced; gauges/levels are reconciled from source.
6. **Interpretation is a UI concern.** Human labels, grouping, icons and formatting live on top of
   the metric catalog, not inside the store.

## Metric model

A metric is identified by `namespace` + `key` (rendered `{namespace}.{key}`) and described by:

| Field         | Values                                                       | Purpose                                                 |
| ------------- | ------------------------------------------------------------ | ------------------------------------------------------- |
| `namespace`   | `catalog`, `blog`, `cms`, `webstore`, `ai`, `platform`       | UI groups a dashboard per namespace                     |
| `key`         | `storage.bytes`, `objects`, `products`, `posts`, `tokens`    | The measured thing                                      |
| `unit`        | `BYTES · COUNT · DURATION_MS · CURRENCY_MINOR · RATIO`       | Formatting / axis labelling                             |
| `kind`        | `COUNTER` (delta, SUM-able) · `GAUGE` (level, point-in-time) | Determines capture path                                 |
| `aggregation` | `SUM · LAST · MAX · PER_SEAT`                                | Reuse the existing `PlanMeteringConfig.AggregationType` |

Examples: `catalog.storage.bytes` (GAUGE/BYTES), `catalog.objects` (GAUGE/COUNT),
`webstore.products` (GAUGE/COUNT), `blog.posts` (GAUGE/COUNT), `ai.tokens` (COUNTER/COUNT).

Producers register definitions through config/seed at startup (same shape as the existing YAML plan
catalog + `BillingSeedRunner` pattern), so the set of metrics is explicit and reviewable.

## Data model

Two tables for Phase 1 — a ledger and a rollup. Nothing else until scale demands it.

**`usage_event` — append-only ledger (time-series source of truth)**

- `event_id` (unique → idempotent dedupe), `subject_type`, `subject_key`, `metric`,
  `kind` (DELTA|SNAPSHOT), `value` (BIGINT; negative deltas for deletes), `unit`,
  `occurred_at` (source time → time buckets), `recorded_at`, `source`, `metadata` JSONB.
- Index `(subject_type, subject_key, metric, occurred_at)`.
- Serves **graphs** (`GROUP BY date_trunc(bucket, occurred_at)`), **gates** via the rollup, and
  **rebuild** after any correction.

**`usage_current` — materialized totals (O(1) read for gates and "consumed" display)**

- `(subject_type, subject_key, metric, window) → value`, `updated_at`.

Rollup tables / monthly partitioning of the ledger are a deferred optimisation, added only when the
`GROUP BY` gets slow.

## Subject & tenant isolation

Usage is isolated the same way the rest of billing is — a **shared `public` schema with
application-layer scoping**, no row-level security and no schema-per-tenant (every existing billing
table — `subscriptions`, `billing_settings`, `refunds`, `webhook_log` — already stores a scope column
and filters on it). The scope column here is the **subject** rather than a bare `tenant_key`.

**Scope columns.** Every `usage_event` / `usage_current` row carries `subject_type` + `subject_key`.
In `MULTI_TENANT` mode the subject is `TENANT / {tenantKey}`, so `subject_key` **is** the tenant key;
in `SINGLE_TENANT` mode it is `USER / {userId}` (per-seat). Resolution reuses
`SubscriptionSubjectResolver`, so consumption is attributed exactly like subscriptions (principle 3).

**Read path — isolation by construction.** The tenant is read **only from the signed JWT** claim,
never from a path/query/header, and every read filters `subject_type = ? AND subject_key = ?`. Unlike
the subscription endpoint — which accepts a `{tenantKey}` path variable and validates it against the
JWT to reject cross-tenant access — the usage endpoints expose **no tenant path variable at all**, so
there is no cross-tenant lookup surface to attack. The scoped reads are indexed: the ledger by
`(subject_type, subject_key, metric, occurred_at)`, the totals by the primary key
`(subject_type, subject_key, metric, window_key)`.

**Ingest path — isolation by trust.** `UsageReportedEvent`s carry a producer-supplied subject that the
layer trusts, exactly as it trusts gateway webhooks. The bus and its producers are internal; the trust
boundary is the producer, not the request.

**Reconciliation — a system-level job.** The gauge reconciliation enumerates all subjects across
tenants (a trusted, input-free path) and scopes each snapshot request to the subject it is
reconciling.

**The catalog is global.** `usage_metric` is platform configuration, not tenant data.

> Known limit: the paged report query accepts nullable subject filters, so a call with no subject
> spans all tenants. Today's only caller always passes the JWT-derived subject; a future
> platform-admin report that reuses it must require a subject explicitly.

## Flow

```
domain svc ──UsageReportedEvent──▶ iqkv.events ──▶ metering consumer ──▶ usage_event
   (catalog, blog, …)                                     │                 │
                                                          ▼                 ▼
                                                    usage_current      graph / report reads
                                                          ▲
  domain svc ──GET /internal/usage/snapshot─▶ metering reconciliation job (ShedLock)
   (source-of-truth SPI)                          (gauges only, self-healing)
```

- **Producers** publish a neutral `UsageReportedEvent` (namespace, metric, subject, value,
  occurred_at, idempotency key) — via a thin shared contract/library, mirroring `foundation-audit-spi`.
  A REST fallback `POST /internal/usage/report` is provided for services without the library.
- **Consumer** dedupes on `event_id` and applies the delta to `usage_current` in one transaction —
  the same ON-CONFLICT idempotency the billing `webhook_log` already uses.
- **Reconciliation job** (`@Scheduled` + ShedLock, like billing's grace job) recomputes each GAUGE
  from a **domain-provided source of truth**, writing a `SNAPSHOT` event (level-over-time for charts)
  and resetting `usage_current`. It corrects drift and missed events.
- **Source-of-truth SPI** keeps the core domain-agnostic: a domain service exposes an internal
  endpoint returning per-subject levels for a metric it owns (catalog returns `SUM(size_bytes)` per
  tenant for `catalog.storage.bytes`). The metering layer calls the SPI and never learns what
  "catalog" is.

## Serving the consumers

| Consumer                   | Surface                                                                                                                                                                                                                                                             |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Graphs / diagrams**      | `GET /usage/series?metric=&from=&to=&bucket=day` → bucketed deltas (bars) and levels (lines)                                                                                                                                                                        |
| **Gates**                  | `UsageGate.assertWithinQuota(subject, metric, requestedDelta)` reads `usage_current` + the allowance in `PlanEntitlement.meters`; returns 402 like `PlanMemberQuotaException`                                                                                       |
| **Reports**                | `GET /admin/usage/reports?...` aggregated by tenant / plan / metric / period; CSV & JSON export                                                                                                                                                                     |
| **UI (domain dashboards)** | Extend the entitlements response with a `consumed` value per quota → the existing `useQuota` hook renders bars/gauges/rings. Group by `namespace` so the UI can present "webstore metrics", "blog metrics", "catalog metrics" clearly, interpreted in domain terms. |
| **Billing (last)**         | An adapter maps a metric to a gateway meter via `PlanMeteringConfig` → `ReportUsageCommand` → gateway                                                                                                                                                               |

## Gates vs. existing entitlement logic

The platform already has **plan-feature gating** — boolean and plan-derived, with no notion of
consumption:

- `PlanFeatureGuard.hasFeature(planCode, featureCode)` / `require(...)` reads a local plan registry
  (`PlanFeatureRegistry` in billing, `PlanResolver` in the shared `foundation-entitlement-plan-resolver-mvc`),
  and throws `PlanFeatureNotAvailableException` → 402. It is duplicated per service and in the gateway.
- The entitlement **source** is billing: `PlanEntitlement` (typed quotas + open feature map), served at
  `GET /api/v1/billing/entitlements/me`.
- IAM enforces `maxUsers` ad hoc via `PlanMemberQuotaException` → 402.

The metering layer is a **different axis** and must not duplicate any of this:

|                 | Existing gate logic              | Metering layer                      |
| --------------- | -------------------------------- | ----------------------------------- |
| Question        | _Is feature X allowed?_          | _How much of metric M is consumed?_ |
| Nature          | Boolean, plan-derived, static    | Quantity, measured, dynamic         |
| Source of truth | plan catalog (`PlanEntitlement`) | `usage_event` / `usage_current`     |

They compose, not compete. A metered capability needs **both**: feature included **and**
consumed + requested ≤ quota.

- The **neutral core** stays domain-agnostic and plan-agnostic — it knows no entitlements.
- The **usage gate** is the only plan-aware piece: it reads the entitlement allowance
  (`PlanEntitlement.meters`, reused verbatim from billing) plus the consumption (`usage_current`),
  and denies with the same 402 semantics as `PlanFeatureNotAvailableException`.
- Existing ad-hoc quota checks (IAM `maxUsers`) are a special case of a usage gate — metric
  `platform.members`, quota `maxUsers`, consumed = member count. They can converge onto this gate
  later; not required now.

So, two gate kinds — one existing, one new:

- **Feature gate (boolean)** — existing `PlanFeatureGuard`; unchanged.
- **Usage gate (quantity)** — new; reuses the entitlement limit and adds the consumption side.

## Extending the entitlement model

Metered caps need a home in the **declared-allowance** model, and the line between _model_ and
_enforcement_ must stay clean.

**Put the allowance in the shared model, typed.** Extend `PlanEntitlement` with a `meters` map,
parallel to the existing boolean `features` map. It carries only the _key + allowance_
(`unit`, `limit`, `period`); the metric's _definition_ (`unit`/`kind`/`aggregation`) lives in the
neutral metric catalog, so billing never learns a domain:

```yaml
entitlement:
  maxUsers: 5
  maxProjects: 3
  features: # boolean / display — unchanged
    priority_support: { title: "Priority Support", value: "false" }
  meters: # typed, enforced
    catalog.storage.bytes: { unit: BYTES, limit: 10737418240, period: MONTH }
    platform.api.calls: { unit: COUNT, limit: 0, period: MONTH }
```

This is documented in the plan-catalog example in
`foundation-billing-service/src/main/resources/application.yml`.

Why a typed `meters` map rather than reusing `features`:

- `PlanFeature.has()` is **boolean** (`value == "true"`); `"0"` (= unlimited), `"false"` and
  `"10240"` become ambiguous in one string map.
- A metered allowance is `limit + unit + period` — more than a number string carries.
- The typed `maxUsers`/`maxProjects` fields exist precisely because a quota typo would be a silent
  runtime bug; metered limits follow the same precedent.

**Do not extend the shared `PlanFeatureGuard` to enforce meters.** That library is the wrong layer:

- It is a **separately published artifact** (`foundation-entitlement-plan-resolver-mvc`, own version,
  consumed by IAM, gateway-layout, catalog, cms, ai-chat, salesroom) — every change is a cross-repo
  release.
- Its `PlanResolver` is a **stale snapshot** (fetched at startup, refreshed roughly every 10 minutes,
  keeps last-known state on failure) — fine for "is feature X in the plan", wrong for "over quota
  _now_".
- A meter gate needs **live consumption** and atomic read-modify-write (reservation); the guard is
  stateless and boolean and has no consumption source.
- Publishing a usage dependency into that lib would force it on consumers that never meter.

Rule: **the shared lib distributes _what a plan declares_; whoever owns the measured resource owns
_enforcement_.** `PlanFeatureGuard` stays boolean-only; the usage gate lives in the metering layer
and pulls the allowance from the extended `PlanEntitlement`.

## Placement & decoupling

The core is **domain-agnostic and consumer-neutral**; billing is merely one of its consumers.

- Initial placement: a self-contained `usage` module inside `foundation-billing-service` (reuses the
  subject resolver, the idempotency pattern and the ShedLock job pattern already there), with **no
  domain imports**.
- The model is intentionally extractable to a standalone `foundation-usage-service` if it grows or
  if billing should not host it — flagged as an open question.
- Domain services depend only on the neutral report contract/SPI, never on billing.
- The shared `foundation-entitlement-plan-resolver-mvc` carries the **allowance** (the extended
  `PlanEntitlement` model) to all services; it never carries consumption or gate logic. Extending its
  record is a versioned release coordinated across its consumers.

## Phasing

- **Phase 1 — the ledger and one metric.** `usage_event` + `usage_current`; metric catalog;
  ingest consumer; reconciliation SPI + job; read APIs (`/usage/series`, `/usage/me`, admin reports);
  add `consumed` to the entitlements response. Pilot metric: `catalog.storage.bytes` /
  `catalog.objects` from the existing venue-asset events (plus an asset-deleted event).
- **Phase 2 — usage gates (compose with existing gates, don't parallel-build).** Extend
  `PlanEntitlement` with the typed `meters` allowance, then add `UsageGate` that joins it with
  `usage_current`, and wire it into the write paths that already check quotas; leave
  `PlanFeatureGuard` (feature gating) untouched.
- **Phase 3 — billing.** Feed `PlanMeteringConfig` → `ReportUsageCommand` for `METERED` plans.
- **Phase 4 — breadth.** Add `webstore.*`, `blog.*`, `cms.*`, `ai.tokens`, `api.requests`.

## Scope outside the core

- `catalog-service`: add an asset-**deleted** publisher (uploaded already exists); expose the
  source-of-truth snapshot endpoint for storage metrics.
- Producers adopt the report contract (shared library or REST).

## Open questions

1. **Placement** — in-billing `usage` module vs standalone `foundation-usage-service`.
2. **Producer contract** — shared library (SPI) vs REST vs raw events; which is the primary path.
3. **Metric catalog governance** — who registers/owns definitions and how they are versioned.
4. **Gauge history** — snapshot cadence for smooth level-over-time charts.
5. **Retention / partitioning** — ledger growth policy.
6. **Granularity** — tenant-only first, user-level as a dimension from day one or later.
7. ~~**Reconciliation SPI shape** — request/response contract for domain-owned snapshots.~~ (resolved — see below)

### Resolved: reconciliation SPI shape

The domain-owned snapshot contract is published in the shared producer library
`foundation-usage-spi` (`com.iqkv.foundation.usage.spi`) as contracts only — no Spring beans. A
domain service exposes it under its own `/api/v1/<domain>` prefix at the conventional path
`UsageSnapshotProvider.PATH` (`/internal/usage/snapshot`); the metering layer pulls it over the
platform's established internal-call convention (a named `RestTemplate` against
`/api/v1/<service>/internal/...`, refreshed on a schedule — the same pattern as `PlanResolver`
fetching `GET /api/v1/billing/internal/plans`).

- `UsageSnapshotProvider.snapshot(UsageSnapshotRequest)` — the source-of-truth entry point.
- `UsageSnapshotRequest(SubjectType subjectType, String subjectKey, List<String> metrics)` — an
  empty `metrics` list means "all metrics the provider owns for this subject".
- `UsageSnapshot(String metric, MetricUnit unit, long value, Instant observedAt)` — a single
  measured level; `value ≥ 0`.
- `UsageSnapshotResponse(List<UsageSnapshot> snapshots)` — an empty list means "nothing to
  reconcile" and is a no-op.

Reconciliation of gauges is therefore: the metering job enumerates registered metrics, calls each
owning provider, and upserts the returned levels into `usage_current` (idempotent). The event-based
`UsageReportedEvent` path remains the primary delta source; the snapshot path corrects drift and
seeds levels that have no delta history.
