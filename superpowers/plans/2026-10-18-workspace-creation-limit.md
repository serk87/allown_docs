# One-created-workspace Limit Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An authenticated user can create at most one currently existing workspace; invitations to other workspaces do not consume the slot.

**Architecture:** A nullable `workspaces.created_by` plus unique partial index is the concurrency authority. The Go API exposes a typed capacity flag and maps only this index's violation to HTTP 409. Web displays the capacity state but also handles a raced 409.

**Tech Stack:** Go, PostgreSQL, React/TypeScript, Vitest, `@task-tracker/ui`.

**Spec:** `docs/superpowers/specs/2026-10-18-task-workspace-history-release-design.md`.

## Global Constraints

- Read `docs/product/repository-workflow.md`, the affected repositories' `AGENTS.md`, `ui-kit/COMPONENTS.md` and `ui-kit/README.md`. Work in clean implementation branches from the production feature ancestry (`backend-team` head `fe4a2c4`, web production ancestor `1dd92eb` at planning time), preserving the prototype and unrelated dirty worktrees. `dev` currently predates production.
- Paths below are relative to `backend-team/` or `web-team/`. Go integration tests require a disposable PostgreSQL database via `TASK_TRACKER_TEST_DATABASE_URL`; local Go is absent at planning time, so obtain an isolated runtime before claiming passes. Never test on the production database.
- Keep identifiers, names, email addresses, auth material and real user content out of Git fixtures, logs and analytics. Use synthetic test data. The workspace list continues to mean memberships, not created workspaces.

## Review Focus

- Simultaneous POSTs by one user: one 201/one 409, exactly one new workspace and membership, and no session switch for the loser (Task 2 tests).
- Invitation to another user's workspace: still allowed to create one's own workspace (Tasks 2 and 3 tests).
- Legacy product-owner membership without proof of creation: no guessed creator or false denial (Tasks 1 and 2 tests).
- Deleting one's created workspace: frees the slot, subject to the existing last-workspace deletion rule (Task 2 test).
- A raced capacity change after GET: UI shows the specific conflict and leaves active workspace unchanged (Task 3 test).

---

### Task 1: Creator migration with conservative legacy attribution

**Files:**
- Create: `backend-team/api/internal/db/migrations/0020_workspace_creator_limit.sql`
- Modify: `backend-team/api/internal/db/db_test.go`

**Interfaces:** Produces nullable `workspaces.created_by UUID REFERENCES users(id) ON DELETE SET NULL` and named unique partial index `idx_workspaces_one_per_creator` (`WHERE created_by IS NOT NULL`). Later tasks rely on this index name to recognize only the creation-limit violation.

- [ ] **Write failing test.** Add `TestWorkspaceCreatorMigrationIntegration` to `db_test.go`: migrate a disposable 0019 schema, insert synthetic unique-owner/same-transaction, ambiguous-owner and two-owner legacy fixtures, apply 0020; assert only provable creator is backfilled, duplicate non-null creator is rejected, null rows remain permitted. Test the proposed evidence rule before committing to it.
- [ ] **Run red.** `cd backend-team/api && go test ./internal/db -run TestWorkspaceCreatorMigrationIntegration -count=1`; expect failure because 0020/column does not exist. If no isolated Go/PostgreSQL runtime is available, set one up rather than interpreting a skipped test as red.
- [ ] **Preflight production read-only.** Confirm each existing workspace's `created_at` equals its sole `product_owner` membership `created_at` (PostgreSQL `now()` in the same transaction), and no inferred creator maps to two workspaces. Equality alone is not sufficient if seed/manual operations could have inserted rows together; inspect provenance. Leave uncertain rows null and report aggregate counts only. If the rule fails, revise this task's migration/test before running it anywhere important.
- [ ] **Implement.** Add forward-only 0020 with the nullable FK, guarded backfill for uniquely proved records, and named unique partial index. Do not edit 0001–0019. Never hardcode production IDs.
- [ ] **Run green and commit.** Run the focused test, then `cd backend-team/api && go test ./internal/db`; expect both exit 0 with integration tests executed (not skipped). Review diff/staged files; commit only migration and test as `feat: track workspace creators`.

### Task 2: Repository and HTTP enforcement

**Files:**
- Modify: `backend-team/api/internal/workspaces/repository.go`, `backend-team/api/internal/workspaces/handler.go`, `backend-team/api/internal/workspaces/repository_test.go`, `backend-team/api/internal/workspaces/handler_test.go`

**Interfaces:** `Repository.CanCreateForUser(ctx context.Context, userID string) (bool, error)`; `ErrWorkspaceCreationLimit`; `GET /api/workspaces` → `{workspaces: WorkspaceDTO[], canCreateWorkspace: boolean}`; duplicate POST → 409 body with stable code `workspace_creation_limit`. Existing `Create`, `Delete` and membership list signatures otherwise stay unchanged.

- [ ] **Write failing tests.** Add `TestRepositoryAllowsOnlyOneCreatedWorkspaceIntegration` (first create sets `created_by`, second yields domain error and no extra row/membership), `TestRepositoryConcurrentWorkspaceCreateIntegration` (two goroutines, one success), `TestRepositoryInvitationDoesNotConsumeCreationSlotIntegration`, `TestRepositoryDeletionReleasesCreationSlotIntegration`, `TestRepositoryUnattributedLegacyWorkspaceDoesNotConsumeSlotIntegration`; add `TestHandlerListsWorkspaceCreationCapacity` and `TestHandlerReturnsCreationLimitConflictWithoutSwitch` using a switcher spy.
- [ ] **Run red.** `cd backend-team/api && go test ./internal/workspaces -run 'TestRepository.*Creation|TestRepositoryInvitation|TestRepositoryDeletionReleases|TestRepositoryUnattributed|TestHandlerListsWorkspaceCreationCapacity|TestHandlerReturnsCreationLimitConflict' -count=1`; expect failures in contract/behavior, with integration tests actually executing.
- [ ] **Implement repository.** Insert `created_by=actor.ID` in the existing create transaction. Detect PostgreSQL code `23505` for *only* `idx_workspaces_one_per_creator` and return `ErrWorkspaceCreationLimit`; do not map slug or other constraints to 409. `CanCreateForUser` checks absence of non-null creator row; the index remains final authority. Existing delete naturally releases the index entry on row deletion.
- [ ] **Implement handler.** Extend `Store` with `CanCreateForUser`; emit the boolean alongside the existing membership list. Map limit error to the named 409 code before calling `SwitchWorkspace`; preserve token denial and other errors.
- [ ] **Run green and commit.** Run focused tests, `cd backend-team/api && go test ./...` and `cd backend-team/api && go build ./cmd/api`; expect exits 0 and no relevant skips. Review staged files; commit `feat: enforce one created workspace per user`.

### Task 3: Web capability and race state

**Files:**
- Modify: `web-team/src/api/workspaces.ts`, `web-team/src/App.tsx`, `web-team/src/App.test.tsx`, `web-team/src/i18n.ts`
- Modify only if required for typed 409: `web-team/src/api/client.ts`

**Interfaces:** Export `WorkspaceListResponse = {workspaces: WorkspaceDTO[]; canCreateWorkspace: boolean}`; `listWorkspaces(): Promise<WorkspaceListResponse>`. Existing `createWorkspace(input)` remains, but exposes the API's 409 code to the caller. App uses the boolean to enable/disable its create action and the server result to decide success.

- [ ] **Write failing tests.** In `App.test.tsx`, add `shows why workspace creation is unavailable`, `invited member may create a workspace`, `409 does not activate a new workspace`, `capacity refreshes after create/delete`, and `first workspace onboarding still works`. Mock the new collection envelope; assert visible UI and outgoing requests, not internal state.
- [ ] **Run red.** `cd web-team && npm test -- src/App.test.tsx`; expect the new tests to fail specifically on capacity/conflict behavior.
- [ ] **Implement.** Validate the boolean in `src/api/workspaces.ts`; adapt every `listWorkspaces` caller to the typed envelope. Use exported UI-kit controls for touched actions/form states. Put Russian/English explanations and errors in `src/i18n.ts`. On 409, retain the active workspace and refresh capacity without pretending creation succeeded.
- [ ] **Run green and commit.** Run `npm test -- src/App.test.tsx`, `npm test`, `npm run build`; expect exits 0. Browser-check invited/at-capacity/onboarding states and keyboard focus. Review staged files; commit `feat: show workspace creation capacity`.

### Task 4: Integration handoff to the combined release

**Files:** No source edits; release evidence belongs with the combined release record.

**Interfaces:** Supplies pinned backend/web SHAs and a verified 0019→0020 migration to `2026-10-18-task-activity-ui-release.md` Task 9.

- [ ] **Exercise contract.** In a disposable API+DB stack, run two accounts through HTTP: own creation, invited membership, second create 409, concurrent create, delete/recreate. Expect no cross-account leakage or false activation.
- [ ] **Verify clean source.** Build from the pinned backend/web/UI-kit SHAs, review full diffs and exact staged paths, push only intended feature branches and compare remote/local SHAs; do not infer a `main` merge from the request to upload.
- [ ] **Hand off.** Record migration test, API/web test and build results plus SHAs for the combined release gate. Do not call this production-complete until Task 9 of the companion plan passes.
