# Task UI, workspace limit and history — release design

Date: 2026-10-18. Status: approved by the user for implementation. Visual source: `allown_web` branch `prototype/task-create-history-ui`, variant A (`/app/prototype-task-ui.html?variant=A`). The prototype is not production code.

## Outcome

The production app uses the approved two-column task creation and task detail UI. People can edit a task in its detail view, read comments and an auditable history in separate tabs, and see the immutable creator (“Владелец”) separately from the optional assignee (“Исполнитель”). A user may create at most one currently existing workspace, regardless of how many other workspaces they join. An observer role is intentionally deferred.

## Invariants and data ownership

- The API and PostgreSQL enforce the workspace creation limit; hiding the button alone is insufficient. Workspace membership, including an invitation to someone else's workspace, does not consume the user's creation allowance. Deleting a workspace releases its creator's allowance. Existing workspaces are attributed to their original owner where that can be determined; ambiguous historical records remain unattributed and are reviewed before migration. A unique database constraint prevents concurrent duplicate creation. A second request returns HTTP 409 without creating a workspace or changing the active session.
- A task's owner is `tasks.created_by`, set by the authenticated creator and never editable. Existing tasks with no recorded creator display a neutral “Владелец неизвестен” state; no assignee is substituted for the creator. The assignee remains optional and editable among eligible members of the task's project. No observer data or controls are introduced.
- The existing `event_log` is the authoritative task history. Every supported task action writes its event in the same transaction as the change: creation, edits to title/description/status/priority/project/assignee/cycle/due date, deletion, and comment creation. No-op updates add no event. New update/delete events include the authenticated actor. Historical events that already lack an actor show a neutral actor label rather than inventing one.
- Comment text lives in `task_comments` and its comments API. History events record only the fact of a comment, actor, timestamp, task identity and comment ID; comment bodies are never copied into `event_log`, history responses, analytics or notifications. The comments tab remains the place to read comment bodies.
- Task keys are permanent. Project moves are limited to projects of the same team and workspace, so the key prefix remains meaningful. A move is atomic, respects source and destination project access, and records the old and new project. If destination status, cycle or assignee is incompatible, the UI must show the resulting changes before confirmation; the API applies the move and all required field adjustments in one transaction and records each changed field. A failed move changes nothing.
- All task reads and changes are constrained by the authenticated workspace and project membership, including the history endpoint and comments. A user who cannot read a task cannot infer its history. API tokens retain their existing project scope. User-generated titles, descriptions and comments do not enter analytics.

## API and storage design

1. Add a forward-only migration for nullable workspace creator identity, backfill where ownership is unambiguous, and add a unique partial index on the creator. Audit existing production ownership before applying it. The workspace collection response indicates whether the current user can create another workspace. Keep the current list of memberships unchanged. On a create-limit conflict, the client shows a specific explanation rather than a generic failure.
2. Add a scoped, paginated `GET /api/tasks/{id-or-key}/history` response ordered newest first, with a stable cursor (`created_at`, event ID). Return typed event kind, actor display data or null, timestamp, task key, changed fields and safe before/after metadata. This endpoint never returns comment body or raw unfiltered event payload. New events preserve enough old/new values to explain property changes; title and description changes may be summarized without repeating their content.
3. Add actor identity to new task update and delete events. Continue using current transactional event append. The existing comment-created event already omits body and should stay that way. Extend task update only as needed for same-team project moves; preserve task ID and key, enforce destination access and field validity, and publish the resulting event through the existing realtime path.
4. Keep existing task and comment endpoints as the source of truth. Extend client runtime validation for new response fields and history DTOs; never infer a successful save solely from local form state.

## Production UI

- Replace the current create-task form and task detail presentation with variant A's approved two-column composition, using exported `@task-tracker/ui` components inside `.tt-theme`. Shared control gaps belong in `ui-kit`, not in one-off app controls. Keep the agreed borderless title/description appearance, UI-kit control radius, 8 px editor inset, and a single focus border.
- In the create view, show the immutable creator and optional assignee above vertically arranged properties. Values look like quiet text until clicked, then open the UI-kit choice control. Priority uses the selected coloured chevron badge; due date starts empty. The task is created only through the real API; “Создать ещё” resets the relevant fields and keeps focus in the title.
- In task detail, click-to-edit title, description, status, priority, project, assignee and due date save through the API. Owner is readable but not editable; a short tooltip says the owner is the task creator. The description editor places the caret at the end of existing text. Save failures retain the previous server value and show an actionable error. Preserve direct links and existing board/list navigation when opening or closing the detail dialog.
- The right column has “Комментарии” and “История” tabs. Comments load and submit through the existing API. History loads from its new endpoint, has empty/loading/error states and a “load more” control until all events have been read. The history tab shows comment activity without comment text. Realtime task changes refresh the current task and activity without a full page reload.
- If the user has already created a workspace, the create-workspace action is unavailable and explains why; the API remains authoritative. An invited member who has not created a workspace may still create one. All strings use the app's Russian/English dictionaries.

## Verification seams

- Backend HTTP API plus isolated PostgreSQL integration tests: one workspace per creator (including concurrent requests and invited membership), 409 response, task creator immutability, actor attribution, complete typed history, cursor stability, comment-body absence, project-move rules, and cross-workspace/project denial. Tests assert public responses and stored side effects, not private helpers.
- Web app interaction tests at the rendered screen/API boundary: create and edit flows, owner versus assignee, project-move confirmation, tab switching, comment submission, history pagination and safe rendering, create-limit state and conflict, keyboard/focus and error recovery. Existing `App.test.tsx` is precedent; avoid testing prototype in-memory state as the production contract.
- Browser verification at the user's 1168×1073 viewport and a narrow viewport: keyboard, focus return, menu edges, no doubled focus border, title/description inset, task creation, direct task link, edits, comments and history. Verify the published CSS and actual API, not merely local builds.
- Release gate: source SHAs and full diff, typechecks, relevant and full tests, production builds, migration backup and restore check, disk/inode checks before and after, dev session/demo seed disabled, Allown-only container changes, health checks and a separate production test task with precise cleanup. Record known pre-existing failures distinctly and keep a forward-fix/rollback path for the schema change.

## Out of scope

Observer membership and notifications, cross-team task moves, changing the creator, comment editing/deletion, bulk history export, unrelated UI migration, and deployment of unrelated services.

## Release dependencies and risks

- Current production release directory is `/srv/task-tracker/releases/task-workflow-20261017`; schema version is `0019`. All three workspaces have exactly one `product_owner`, and the largest observed owner-membership count for one user is one. Ownership role is not proof of original creator for every legacy row; verify the attribution rule against the existing records before migration.
- The host currently has 3.6 GB free, below the 5 GB pre-build threshold in the repository workflow. Estimate artifact/build size and free only recoverable Allown resources or arrange more capacity before production build. Keep the previous known-good API/web images and database backup for rollback.
- Local Go is unavailable in the current environment; backend verification requires an isolated Go runtime and a non-production test database. Production database must not be used for the test suite.
