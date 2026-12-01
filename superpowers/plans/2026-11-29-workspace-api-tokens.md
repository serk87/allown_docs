# Workspace API Tokens Implementation Plan

> **For agentic workers:** User-selected hc run, Terra 6.1 xhigh implementation, Sol 6.1 xhigh independent review. Functional verification replaces new automated tests/full suites.

**Goal:** Manage integration tokens in workspace settings with optional expiry, revocation and 7/30-day usage.

**Architecture:** Extend existing token repository/handlers; aggregate one authenticated PAT request per day; web-owned workspace-scoped controller and existing UI-kit controls. No secrets in persistent client storage or analytics.

**Tech Stack:** Go/PostgreSQL, React/TypeScript, @task-tracker/ui, Storybook, OpenAPI.

**Spec:** [workspace API tokens design](../specs/2026-11-29-workspace-api-tokens-design.md).

## Global constraints / review focus

- Isolated `output/workspace-api-tokens-20261129/{backend,web,ui-kit}` from reviewed copy-unassigned B/W and c09. Preserve metadata-only C removal and later merge Checklist UI kit.
- Default expiry omitted/null means forever until revoke; future timestamp optional. No automatic refresh/OAuth feature.
- Owner all / lead own / developer denied; foreign workspace/token not disclosed. Cookie CSRF management only; PAT scopes on ordinary API stay intact.
- Exactly once per HTTP request despite repeated session-provider calls; aggregate failures must not alter already completed responses or break streaming/upgrade interfaces.
- Prevent late response/secret crossover on workspace change, and POST intent crossover through optional expectedWorkspaceId compare.
- Protect token/name/project fields from replay in portal content as well as ordinary DOM. No raw keys in API lists/logs/URLs/storage or usage rows.
- UTC 7/30 zero-filled days; expired/revoked/invalid tokens, concurrent counts and clock boundaries need actual functional checks.

## Task 1: Token backend and usage

Files: `api/internal/tokens/{repository.go,handler.go,management.go,usage_middleware.go}`, `httpapi/router.go`, new `0022_api_token_usage_daily.sql`, OpenAPI and changelog.

- [ ] Extend CreateInput/POST with optional expiresAt and expectedWorkspaceId; validate before insert, bind workspace to authenticated membership, no-store secret response.
- [ ] Add `GET /api/tokens` metadata and managed DELETE: owner sees/manages all, lead only own, no secret/hash. Preserve ordinary token authentication and expiry/revocation checks.
- [ ] Add `GET /api/tokens/{id}/usage?period=week|month`, same access, UTC range/zero fill/totals, reject invalid periods.
- [ ] Add daily table and request-context observation/middleware: validated token ID only, one final count, atomic UPSERT, best-effort failure. Keep response-writer semantics for allowed routes.
- [ ] Actual API/DB verify roles, other workspace, missing CSRF, expiry/null/past/invalid, no-store, valid/scope-denied/invalid/revoked/expired PAT, duplicate provider calls and 7/30 ranges; build/vet/spec check.

## Task 2: UI kit and Integrations panel

Files: kit TextField/input props, story/catalog; web `features/settings/WorkspaceSettingsPage.tsx`, new Integrations panel/API client/CSS and changelog.

- [ ] Add minimal generic inputClassName if needed, preserve all existing examples, build types/kit/Storybook and inspect standalone story keyboard/narrow screen.
- [ ] Create/list/status/revoke form and one-time secret dialog; use UI kit, scopes without search, expiry optional with timezone clarity, no duplicated generic controls.
- [ ] Add statistics period/metrics/history/table, loading/error/empty and honest collection-start wording. Keep existing global shell responsive behavior outside this local scope.
- [ ] Key controller/requests by workspace, retain no old secrets/responses, send expectedWorkspaceId on create. Protect all input and portal content with replay classes.
- [ ] Browser with actual local API: create/copy/close/reload, scopes, expiry, stats and revoke; owner/lead/developer; deferred workspace switch; no secret in storage or screenshots. Run build/type checks only, freeze source manifest and request Sol review.

## Task 3: Integration and release

- [ ] Merge backend 0022/router/OpenAPI with checklist 0021, web/settings with task changes, and both UI-kit branches. Keep new copies unassigned with copied checklist state.
- [ ] Independently review source/artifacts; build from exact clean source SHAs; regenerate public reference with all routes and correct auth help/expiry semantics.
- [ ] Validate migrations and backup/restore on isolated PostgreSQL before production. Keep production API migrations/seed/dev disabled; use explicit reviewed migration command after verified backup.
- [ ] Functionally verify joined browser→API→DB→UI flow and access/statistics boundaries; publish only necessary Allown services, check public hashes/health and preserve others.
- [ ] Remove only own fixtures/resources, retain schema/data on app rollback, record source/release/proof and any remaining limitations.
