# Bulk task deletion implementation plan

> For agentic workers: use the existing hc development/review agents; functional verification replaces test-first steps at the user's explicit request.

**Goal:** delete selected project tasks atomically with confirmation and the same semantics/access as individual deletion.
**Architecture:** bounded batch HTTP handler + one repository transaction, existing project selection + UI-kit dialog, guarded list/count refresh. Backend owns authorization and state.
**Tech stack:** Go/PostgreSQL, React/TypeScript, @task-tracker/ui.
**Spec:** ../specs/2026-11-29-bulk-task-delete-design.md

## Constraints

- Branch from currently published B951a902/W84c30ec/Udf1051b/L4e191d3; preserve existing user-dirty original web.
- No new tests or suites; functional browser/API/DB checks, Go build/vet, UI type/build, contract validation allowed.
- No schema migration and no hard deletion; copy remains unassigned and includes checklists.
- Cookie CSRF, PAT scopes, project/team/workspace access and safe event payloads unchanged.

## Review focus

- Mixed accessible/inaccessible/deleted IDs roll back the entire transaction.
- Pending confirmation/response and count refresh do not cross workspace/project/filter or resurrect stale counts from a preceding copy request.
- Deterministic locking and 409 mapping protect concurrent edits/delete/copy; no post-commit false failure.
- Lost response is uncertain; UI must not claim nothing was removed or silently issue another batch.
- Keyboard focus/Escape, two-account access, checklist invisibility after deletion and new PAT usage accounting remain correct.

## Task 1 — backend and contract

Files: tasks handler and a focused batch-delete module; httpapi/router.go; contracts/openapi.yaml; CHANGELOG.md. Keep legacy TaskDeleter interfaces/fakes compatible via an optional batch interface.
- [ ] Trace single Delete, copy access and row-lock helpers.
- [ ] Implement bounded POST /api/tasks/delete returning deletedTaskIds, atomic deterministic locking/auth/events and conflict/error mapping.
- [ ] Functionally verify 2 users/workspaces, cookie/PAT/CSRF, UUID duplicates/100/101/body limits, mixed authorization, concurrent actions and rollback using isolated PostgreSQL.
- [ ] Verify success means hidden tasks/checklists and unchanged unrelated rows; injected post-commit notification error must not report a failed deletion.
- [ ] Go build/vet, structural OpenAPI checks and exact diff review; no migration or automated suites.

## Task 2 — project UI

Files: web/src/api/tasks.ts or focused module, web/src/features/tasks/DeleteTasksDialog.tsx, web/src/App.tsx, local layout only if needed, CHANGELOG.md.
- [ ] Use existing bulk selection; add delete action and accessible count confirmation from UI kit.
- [ ] Preserve the requested ID snapshot; pending/duplicate-submit/error/unknown-result state, cancel/Escape/focus return.
- [ ] On success refresh tasks/counts, clear selection/placements/closed deleted detail; sequence and workspace guards reject stale refreshes.
- [ ] Functional Chrome actual API walkthrough at desktop/narrow: cancel/no mutation, confirm, refresh/counts, empty last list, error/retry, workspace/project/filter switches, copy-refresh race.
- [ ] Build web against clean unchanged/new reviewed kit and freeze source hashes for independent Sol review.

## Task 3 — reference and release

- [ ] Rebuild bundled reference from final contract/head; expect baseline 75 + one operation, verify actual count.
- [ ] Review final source/commits and static compiled artifacts. Pack/release without schema changes or production task mutations for QA; exact image preflight uses only owned synthetic data.
- [ ] Preserve current runtime flags false, source checklist/token behavior and all non-target services. Update only needed API/app-web and then landing.
- [ ] Public read-only browser/assets/auth smoke; clean owned test resources and record release provenance/results.
