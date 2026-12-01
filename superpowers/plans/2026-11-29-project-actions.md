# Project Actions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Execution is delegated through `hc run` as explicitly requested by the user.

**Goal:** Deliver viewport cookie consent, a published API guide, bulk task copying, and cascade project deletion.

**Architecture:** Independent landing work and two full-stack feature branches share verified production baselines. Combine the two application changes in a separate integration checkout, then review and verify that exact snapshot.

**Tech Stack:** Static HTML/CSS/JS, React, `@task-tracker/ui`, Go 1.23, PostgreSQL 16.

**Spec:** `../specs/2026-11-29-project-actions-design.md`.

## Global Constraints

- Preserve other worktrees and users' unfinished changes.
- Only UI kit components for changed React controls; preserve profile, settings and task history.
- Cookie + CSRF and PAT scopes follow actual handlers; all source and target projects require access.
- Test records live only in an isolated PostgreSQL environment.
- Release only necessary Allown services and verify the published version.

## Review Focus

- Hidden selection after filters/refetch must never copy unseen tasks.
- A late response must not update another workspace after switching.
- Concurrent copies from different sources must not duplicate team task numbers.
- Cascade deletion must preserve workspace users and another project's live data/history.
- A shared workflow must survive while referenced and be removed after its final project is deleted.

## Tasks

- [x] Confirm actual production SHAs and isolate worktrees.
- [x] Fix landing consent containment in `allown-local-overrides.css`, shared `cookie-consent.css` and `allown-runtime.js`; verify analytics acceptance/rejection and regeneration.
- [x] Add `allown-homepage/docs/api/`, footer links and navigation tests; validate real API examples.
- [x] Implement `api/internal/tasks/copy.go`, handler/router/OpenAPI and task-list selection/dialog/API parser.
- [x] Implement `api/internal/projects/delete*.go`, router/OpenAPI, notification locking, project settings confirmation and App navigation.
- [x] Review source independently; fix selection/count refresh, workspace generation and workflow cleanup regressions.
- [x] Combine exact feature diffs in backend/web integration branches; retain both routes, contracts and UI callbacks.
- [x] Run current targeted SQL tests, full Go suite with pristine-baseline comparison, Go build, full web tests and production build.
- [x] Run browser selection/copy and deletion flows; confirm desktop/mobile layout and prior features.
- [x] Record final review and source SHAs; publish authorized deliverables and verify actual API/assets/health.

## Verification commands

Backend: `go test -count=1 -v -run Copy ./internal/tasks`; `go test -count=1 -v ./internal/projects ./internal/notifications`; `go test -count=1 ./...`; `go build ./...`. SQL verification requires `TASK_TRACKER_TEST_DATABASE_URL` pointing only at the isolated database.

Web: `npm test`, `npm run build`; with Node 26 use the documented local-storage test option when required by existing tests. UI kit: build the pinned local package before consuming it. Landing: `npm test`, `npm run build`, repeat the generator, inspect diff, then browser geometry/consent/navigation checks.

The initial raw-source remote formatter was rejected by automatic permission review. Verification now uses an official local Go toolchain and an SSH tunnel to the isolated test database; source files are not transferred for testing.

Final results and production paths: `../../product/2026-11-29-project-actions-release.md`. The full Go suite retains the same 30 baseline failures; there are no new failures, both builds pass, and all new SQL/browser scenarios pass.
