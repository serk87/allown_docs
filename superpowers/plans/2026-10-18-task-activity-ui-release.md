# Task Activity, Variant A UI and Production Release Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship the approved variant A task creation/detail UI, inline editing, comments and privacy-safe task history, together with the workspace cap, to `https://allown.ru/app/`.

**Architecture:** `tasks` and `task_comments` remain write models; `event_log` is the history source. Backend owns typed history and project-move preview/commit contracts; web commits state only from API responses. Reusable quiet controls live in `@task-tracker/ui`, while task composition/state live in web. Release pins all repository SHAs.

**Tech Stack:** Go, PostgreSQL, React/TypeScript, Vitest/Testing Library, `@task-tracker/ui`, Storybook, Docker Compose.

**Spec:** `docs/superpowers/specs/2026-10-18-task-workspace-history-release-design.md`. Companion: `docs/superpowers/plans/2026-10-18-workspace-creation-limit.md`.

## Global Constraints

- Read repository workflow, `backend-team/AGENTS.md`, `web-team/AGENTS.md`, `ui-kit/AGENTS.md`, `ui-kit/COMPONENTS.md`, `ui-kit/README.md` and backend deploy runbook. Work from clean branches on the current production ancestry, preserve approved prototype `df91a6c` and unrelated dirty checkouts; `dev` predates production. Recheck all SHAs before work: backend `fe4a2c4`, web production ancestor `1dd92eb`, UI kit `567413e`, production schema 0019 at planning time.
- Paths below are relative to `backend-team/`, `web-team/` or `ui-kit/`. Use red/green/refactor per task. Run Go integration tests with `TASK_TRACKER_TEST_DATABASE_URL` pointed only to a disposable PostgreSQL database; local Go is absent at planning time. Skipped integration tests are not passes.
- Owner = immutable `tasks.created_by`; assignee optional and editable; observer deferred. History never contains comment body. No user-generated text goes to analytics. Use exported kit components inside `.tt-theme` with `@task-tracker/ui/styles.css`; add missing shared controls to kit first, with story/catalog/test. App CSS handles layout, not control behavior.

## Review Focus

- Same-timestamp history pages: no duplicate/missing events with `(created_at DESC,id DESC)` cursor (Task 2 tests).
- Unauthorized project or project-scoped token: cannot infer task existence from history or move preview (Tasks 2 and 3 tests).
- Stale project-move preview: 409 and fresh preview, never silent status/cycle/assignee reset (Tasks 3 and 6 tests).
- Realtime event during an open editor: committed data refreshes without discarding unsaved draft (Tasks 6 and 7 tests).
- Long assignee names, browser-edge menus, focused textarea/date: no avatar overlap, clipped menu or doubled border at 1168×1073/narrow viewport (Tasks 1, 5–8 checks).

---

### Task 1: Reusable quiet editors and rich choice trigger in UI kit

**Files:** Modify `ui-kit/src/forms.tsx`, `selection.tsx`, `overlays.tsx`, `styles.css`, `tokens.ts`, `index.ts`, `interaction.test.tsx`, `src/showcase/Overview.tsx`, `COMPONENTS.md`; create separate `src/stories/QuietFields.stories.tsx` and `src/stories/QuietSelect.stories.tsx` (and update component Docs example).

**Interfaces:** `TextFieldProps.appearance?: 'default'|'quiet'`; `TextAreaProps.appearance?: 'default'|'quiet'`; `SelectProps.appearance?: 'default'|'quiet'`; `SelectProps.renderValue?: (selected: SelectOption | null) => ReactNode`; `DialogProps.className?: string` for app layout. Quiet controls use one focus border, UI-kit button's 4 px control radius and 8 px text inset; existing defaults unchanged.

- [ ] **Write failing tests.** `interaction.test.tsx`: quiet fields lack resting border, have a single focused outline/ring; selected avatar/badge renderer remains accessible; long option name has independent flex width; Escape/outside click/focus return and keyboard selection work; Dialog accepts app layout class without changing semantics.
- [ ] **Run red.** `cd ui-kit && npm test -- src/interaction.test.tsx`; expect new assertions/types to fail.
- [ ] **Implement.** Add only the public props above, an exported control-radius token derived from kit button radius, focused CSS, stories and catalog/Docs/Overview examples. Do not add task-specific logic to kit.
- [ ] **Run green/visual.** `npm run typecheck`, `npm test`, `npm run build`, `npm run build-storybook`; expect exit 0. Browser-check each changed individual story at 1168×1073 and narrow width for menu edges, keyboard, focus and avatar text.
- [ ] **Commit.** Review staged diff and commit only UI kit changes as `feat: add quiet editable controls`.

### Task 2: Actor-complete, scoped task history API

**Files:** Modify `backend-team/api/internal/tasks/repository.go`, `handler.go`, `repository_test.go`, `handler_test.go`, `api/internal/comments/repository_test.go`, `api/internal/httpapi/router.go`, `router_test.go`; create `backend-team/api/internal/tasks/history.go` and `history_test.go`; add a forward migration only if an index is measured necessary.

**Interfaces:** `History(ctx context.Context, workspaceID, identifier string, limit int, cursor string) (TaskHistoryPage, bool, error)` on a `HistoryReader`; `TaskHistoryPage{Events []TaskHistoryEvent, NextCursor *string}`; `GET /api/tasks/{id-or-key}/history?limit=20&cursor=<opaque>` returns `{events:[{id,kind,actor,createdAt,taskKey,changedFields,changes}],nextCursor}`. `kind` is one of `created|updated|deleted|comment_created`; `actor` is task-user DTO or null. Default limit 20, max 50. `changes` has safe non-text before/after metadata; title/description expose only changed-field names, never content.

- [ ] **Write failing tests.** `TestHistoryOrdersEqualTimestampsWithoutGapsIntegration`, `TestHistoryHidesCommentBodyIntegration` (unique sentinel absent from JSON/event payload), `TestHistoryRespectsProjectAndTokenScopeIntegration`, `TestHistoryShowsNullLegacyActorIntegration`, `TestHistoryReadsSoftDeletedTaskForAuthorizedUserIntegration`, `TestUpdateAndDeleteEventsCarryActorIntegration`, `TestNoopUpdateWritesNoEventIntegration`; handler tests assert 200/400 malformed cursor/404 out-of-scope and max-limit behavior.
- [ ] **Run red.** `cd backend-team/api && go test ./internal/tasks ./internal/comments ./internal/httpapi -run 'TestHistory|TestUpdateAndDeleteEventsCarryActor|TestNoopUpdateWritesNoEvent' -count=1`; expect failures with integration tests executed.
- [ ] **Implement events.** Append authenticated actor on update/delete using existing `projectaccess.WithUser` context, in the same transaction as row change. Keep comment event metadata-only and old null actors null.
- [ ] **Implement history.** Resolve task ID/key including soft-deleted row under task/project read scope; use `event_log` with lexicographic `(created_at,id)` cursor, explicit event-type allowlist and typed DTO mapping, never raw payload. Register exact history route before generic item route, preserving cookie/token auth and 404 privacy. Add index only after query-plan evidence.
- [ ] **Run green/commit.** Run focused tests, `cd backend-team/api && go test ./...`, `cd backend-team/api && go build ./cmd/api`; expect exit 0. Review staged diff; commit `feat: expose privacy-safe task history`.

### Task 3: Safe same-team project move

**Files:** Modify `backend-team/api/internal/tasks/repository.go`, `handler.go`, `repository_test.go`, `handler_test.go`, `api/internal/httpapi/router.go`; create `backend-team/api/internal/tasks/move.go` if it keeps preview/commit decision shared.

**Interfaces:** `PreviewMove(ctx context.Context, workspaceID, identifier, destinationProjectID string) (TaskMovePreview, bool, error)`; `GET /api/tasks/{id-or-key}/move-preview?projectId=<uuid>` returns `{taskUpdatedAt,destination,changes,requiresConfirmation}`. Extend `UpdateTaskInput` JSON with `projectId`, `expectedUpdatedAt`, `confirmResets`; project PATCH requires `expectedUpdatedAt`. Stale or unconfirmed destructive reset returns 409 (`task_move_preview_stale` or `task_move_confirmation_required`) with fresh preview. Success returns the usual `TaskDTO`, preserving ID/key/owner.

- [ ] **Write failing tests.** `TestMovePreservesKeyWithinTeamIntegration`, `TestMovePreviewsAndAppliesStatusCycleAssigneeResetsIntegration`, `TestMoveKeepsCompatibleFieldsIntegration`, `TestMoveRejectsCrossTeamAndWorkspaceIntegration`, `TestMoveChecksBothProjectScopesIntegration`, `TestMoveRejectsStaleOrUnconfirmedResetIntegration`, plus handler/API-token cases. Assert failed moves leave both task row and event count unchanged.
- [ ] **Run red.** `cd backend-team/api && go test ./internal/tasks -run 'TestMove' -count=1`; expect failures with disposable DB tests executed.
- [ ] **Implement shared decision.** Under source task and destination project access, require same team/workspace; compute destination default status for incompatibility, clear invalid cycle/assignee, keep compatible values. Preview and locked PATCH invoke the same decision. Require precondition and explicit reset confirmation, then update project plus affected fields and append one event listing each changed field in the same transaction; publish through existing realtime path. Never change key or `created_by`.
- [ ] **Run green/commit.** Run focused tests, full `go test ./...` and `go build ./cmd/api`; expect exit 0. Review staged diff; commit `feat: move tasks safely between team projects`.

### Task 4: Typed web task, comment and history clients

**Files:** Modify `web-team/src/api/tasks.ts`, `client.ts` only if typed HTTP error handling is missing, `src/features/tasks/taskTypes.ts`; create `src/api/comments.ts`, `taskHistory.ts` and focused `*.test.ts` files.

**Interfaces:** `updateTask(id: string, patch: UpdateTaskInput): Promise<TaskDTO>`; `previewTaskMove(id: string, projectId: string): Promise<TaskMovePreview>`; `listTaskComments(id: string): Promise<TaskComment[]>`; `createTaskComment(id: string, body: string): Promise<TaskComment>`; `listTaskHistory(id: string, cursor?: string): Promise<TaskHistoryPage>`. Align DTOs exactly with Tasks 2–3 and backend's existing comment API; expose typed HTTP status/code for 409.

- [ ] **Write failing tests.** Parser tests reject malformed history cursor/event/actor and malformed comment DTO; mutation tests assert encoded IDs/query, server response use, 409 code, null creator, and sentinel comment body appearing in comments but not history DTO.
- [ ] **Run red.** `cd web-team && npm test -- src/api`; expect new tests to fail on missing clients/contract.
- [ ] **Implement.** Add runtime-validated clients; reuse existing task helpers where possible. Do not infer a successful save from local patch data.
- [ ] **Run green/commit.** `npm test -- src/api`, `npm test`, `npm run build`; expect exit 0. Review staged diff; commit `feat: add typed task activity clients`.

### Task 5: Production create-task variant A

**Files:** Modify `web-team/src/App.tsx`, `src/App.test.tsx`, `src/i18n.ts`, `src/styles.css`; create `src/features/tasks/CreateTaskDialog.tsx` if it reduces `App.tsx` coupling. Leave `src/prototypes/task-ui/*` as reference, not runtime data.

**Interfaces:** `CreateTaskDialog` consumes current session user, available projects/statuses/eligible assignees and existing `createTask` client; emits the returned `TaskDTO` via `onCreated(task, createAnother)` and calls `onClose()`. No owner input; owner comes from authenticated API creator.

- [ ] **Write failing tests.** In `App.test.tsx`: `creates task from two-column dialog`, `shows immutable creator and empty assignee/due`, `uses selected priority badge`, `create another resets draft and focuses title`, `failed POST preserves draft`, `Escape restores opener focus`. Assert actual POST and server task values.
- [ ] **Run red.** `cd web-team && npm test -- src/App.test.tsx`; expect new cases to fail.
- [ ] **Implement.** Adapt approved variant A composition using kit `Dialog`, quiet `TextField`/`TextArea`/`Select`, `Avatar`, `PriorityBadge`, `Button` and existing date control. Show owner tooltip “Владелец — пользователь, создавший задачу”; no “без изменения”. Quiet selectors keep plain selected display until click. Due starts empty; title/description 8 px inset, kit 4 px radius and one focus border. Put RU/EN copy in `i18n.ts` and keep existing list/board callbacks.
- [ ] **Run green/visual/commit.** `npm test -- src/App.test.tsx`, `npm test`, `npm run build`; expect exit 0. Browser-check 1168×1073/narrow, keyboard, focus and menu edges. Review staged diff; commit `feat: ship variant A task creation`.

### Task 6: Production task detail and inline edits

**Files:** Modify `web-team/src/features/tasks/TaskDrawer.tsx`, `TaskProperties.tsx`, `src/App.tsx`, `src/App.test.tsx`, `src/i18n.ts`, `src/styles.css`; create `src/features/tasks/TaskDetailDialog.tsx` if extracted. Replace affected duplicate controls with kit components rather than retaining two live detail forms.

**Interfaces:** `TaskDetailDialog` consumes `taskId: string|null`, `onClose`, `onTaskChanged(task:TaskDTO)` and the clients from Task 4. Direct `/app/tasks/<key>` and list/board selection resolve to the same detail experience. Draft editor state is separate from last server `TaskDTO`.

- [ ] **Write failing tests.** `App.test.tsx`: click title/description/status/priority/project/assignee/due to edit and PATCH; owner is read-only; description edit caret starts at end; save failure retains prior server value and draft for retry/cancel; move preview lists resets and asks confirmation; stale 409 refreshes preview; task key/link stable; direct route and board/list close navigation preserve focus.
- [ ] **Run red.** `cd web-team && npm test -- src/App.test.tsx`; expect new cases to fail.
- [ ] **Implement.** Replace drawer presentation with approved two-column dialog. Use kit controls for every touched field; save each change using returned `TaskDTO`. For project move, fetch server preview, display destination and all resets, PATCH with `expectedUpdatedAt` and `confirmResets`, and refresh on 409. Keep owner read-only with creator tooltip and unknown-owner neutral state. On entering description edit, place caret at end once (not on every focus); prevent realtime refresh from replacing active draft.
- [ ] **Run green/visual/commit.** `npm test -- src/App.test.tsx`, `npm test`, `npm run build`; expect exit 0. Browser-check direct link, list/board opening, 1168×1073/narrow, keyboard/focus, no doubled borders. Review staged diff; commit `feat: edit task details in place`.

### Task 7: Comments/history tabs and realtime refresh

**Files:** Modify `web-team/src/features/tasks/TaskDetailDialog.tsx` (or `TaskDrawer.tsx` if kept), `src/App.test.tsx`, `src/i18n.ts`; create `src/features/tasks/TaskActivity.tsx`; integrate `src/api/realtime.ts` without changing its public contract unless required.

**Interfaces:** `TaskActivity({taskId,taskKey,revision}:{taskId:string;taskKey:string;revision:number})` uses Task 4 clients, owns `Комментарии|История` tab state, cursor, comment draft and request cancellation. Parent increments revision on committed task/realtime changes.

- [ ] **Write failing tests.** `App.test.tsx`: separate tabs; comment body visible only in comments tab, absent from history even with sentinel; submit/retry; loading/empty/error; `load more` until null cursor; null actor label; realtime refresh without full navigation; task switch cancels old page; active editor draft survives refresh.
- [ ] **Run red.** `cd web-team && npm test -- src/App.test.tsx`; expect new cases to fail.
- [ ] **Implement.** Render comments from comments API, history from typed endpoint only. Use kit `TextArea`, `Button` and appropriate tabs (extend kit with separate story first if existing SegmentedControl cannot express accessible tabs). Use AbortController/sequence guard on task/tab changes; append pages only for matching task/cursor; refresh task/activity from realtime.
- [ ] **Run green/visual/commit.** `npm test -- src/App.test.tsx`, `npm test`, `npm run build`; expect exit 0. Browser-check tab keyboard, focus, comments, history pagination and comment-body privacy. Review staged diff; commit `feat: add task comments and history tabs`.

### Task 8: Cross-repository integration gate

**Files:** No new feature code; fixes return to their owning task/repository.

**Interfaces:** Produces pinned backend, web and UI-kit SHAs plus test/browser evidence for Task 9. Requires the companion workspace-limit plan through Task 3.

- [ ] **Build clean.** From pinned SHAs and a disposable 0019→newest PostgreSQL, run backend `cd api && go test ./...` and `go build ./cmd/api`; UI kit `npm run typecheck`, `npm test`, `npm run build`, `npm run build-storybook`; web `npm test`, `npm run build`. Expect zero exits and no relevant skips. Compare with baseline for unrelated failures.
- [ ] **Exercise full contract.** With two users and a project-scoped token, test workspace cap/invitation, task create/edit/move, immutable owner, comment-body sentinel only in comments, all history kinds/cursor, cross-project/workspace denial. Search event/realtime/analytics outputs for sentinel (must be absent).
- [ ] **Browser proof.** At 1168×1073 and narrow width: direct link/list/board, focus return, title/description radius/inset/caret/single border, avatar/priority selectors, date, comments/history loading and errors, realtime changes. Use synthetic data and record results without user content.
- [ ] **Review/push.** Review complete diffs and staged paths per repository, preserve unrelated edits, commit remaining coherent fixes, push only intended feature branches, compare remote SHAs. Do not silently merge unfinished branches into `main`.

### Task 9: Production release and published verification

**Files:** No source edits unless deployment script/config needs a reviewed, owned fix. Runtime: `/srv/task-tracker` on `root@172.16.0.61`; URL: `https://allown.ru/app/`.

**Interfaces:** Consumes pinned SHAs/evidence from Task 8 and workspace-limit companion plan; produces release ID, schema version, backup/restore evidence, health and browser/API checks.

- [ ] **Preflight.** Inventory exact Allown containers, current symlink and schema, disk/inodes and production workspace-creator attribution. At planning time only 3.6 GB is free, below the workflow's 5 GB threshold: estimate artifacts and reclaim only verified recoverable Allown resources while retaining rollback images/releases, or obtain capacity. No broad Docker prune and no unrelated-service changes.
- [ ] **Backup gate.** Before schema/data change, create database backup, verify archive and restore it to isolated storage; record checksum/location without secrets. Confirm creator backfill/index preconditions and that dev sessions/demo seed are disabled.
- [ ] **Deploy.** Build from clean pinned backend/web/UI-kit SHAs, compare full source diff (including CSS import, entrypoint, migration and config), apply forward-only migrations and start only necessary Allown API/web/worker containers. Keep prior known-good artifacts and documented forward-fix/rollback path. Check disk/inodes after build and after launch.
- [ ] **Verify published product.** Check health and runtime logs, schema, published HTML/CSS, authenticated create/edit/move/comments/history and duplicate-workspace 409 with isolated test data. Test unauthorized history/preview responses and confirm unrelated services remain running. Identify exact synthetic IDs before removing only records created by this release check; never delete user data or a DB volume.
- [ ] **Report.** Distinguish commit, push and actual deploy. State backend/web/UI-kit SHAs, release ID/schema, test and browser results, backup/restore proof, host health and unresolved issues. Do not report success from a local build alone.
