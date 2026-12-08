# Member deletion permissions implementation plan

**Goal / user requirement:** Участник (`developer`) может редактировать доступные проекты и задачи, но не удалять их.

**Architecture:** Allow member updates to name/description/icon of accessible projects, while keeping project deletion's existing owner/team-lead restriction. Apply that existing elevated role gate to individual and bulk task deletion, independently of cycle-management grants. Thread an explicit `canDeleteTasks` boolean from the active workspace to every task dialog and the project bulk toolbar; missing permission denies the action.

**Stack:** Go HTTP API, React/TypeScript, existing @task-tracker/ui controls.

## Tasks

- [x] Add failing HTTP regressions for member single/bulk DELETE (including write-scoped token), allowed owner/lead deletion, missing checker, and member PATCH. Existing project deletion tests cover denial for members.
- [x] Restrict deletion handlers with the existing owner/lead checker; leave editing unchanged. Allow project presentation PATCH through the member edit gate; preserve project visibility checks and cookie-only/CSRF requirements. Update OpenAPI and changelog.
- [x] Add failing app regressions for member task actions on project/all-tasks/my-tasks/direct routes and preserved title editing. Hide task deletion menu/confirmation and bulk action unless `canDeleteTasks`; propagate the flag from the current workspace, including role refreshes. Preserve existing project menu restriction.
- [x] Run affected Go tests/vet/build, web tests/typecheck/build, browser checks for member vs owner/administrator, and review the complete diff.

## Review focus

Single versus bulk requests; bearer write scope does not override member role; missing checker denies deletion; all entry routes use the active workspace role; editing and administrator deletion still work. No schema or user-data changes. The user subsequently requested commit, push and deployment; publish exact committed sources and verify the live API and UI.

## Verification

- 136/136 web tests; TypeScript and web production build passed.
- Go tasks, projects and permissions packages passed; API vet and build passed.
- Full API run has four pre-existing token-test failures, reproduced on unchanged base `0b3fb89`: TestRouterMountsTokenCreateRoute, TestHandlerCreatesToken, TestHandlerRejectsDeveloperTokenCreation, TestHandlerRevokesToken.
- 14 browser scenarios cover three roles, project/all/my/direct task entry, title and project editing, mobile width and a conflicting session versus active workspace role.
- Final review P1 fixed: current membership role is rechecked under the workspace transaction lock, with the membership row held through commit. Single and bulk PostgreSQL regressions observed RED then GREEN; task remains unchanged after demotion. Handler refusal maps to 403.
- Final review P2 fixed: project deletion confirmation is gated by active role and its target is reset when deletion permission is lost. Regression observed RED then GREEN.
- Temporary PostgreSQL used its own container, no network or published ports, and in-memory data. Production services and data were not changed.
- Commit, push and deployment were subsequently authorized; their actual results are recorded in the release report.

## Published release

User-authorized commit/push/deploy completed on 2026-12-08. API commit `93336cba98019f19f6d3a43017f28c1654d6e1ee`, web commit `082162378476d9669ef937aa146fb232096faa75`, policy snapshot `5ad243e108b51f0f2b4c8feeb321b33cb22ed8ff`. Remote branch SHA checks matched. The release report records 20 successful real HTTPS API checks and 5 real-browser/live-API scenarios, healthy targets, unchanged schema and non-target services, exact published hashes, removal of synthetic records/sessions, and rollback instructions.
