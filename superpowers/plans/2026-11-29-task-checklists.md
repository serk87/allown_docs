# Task Checklists Implementation Plan

> **For agentic workers:** Use the user's selected `hc run` workflow: development gpt-6.1-terra xhigh, independent analysis/review gpt-6.1-sol xhigh. Functional verification replaces new automated tests and full suites by explicit user instruction.

**Goal:** Add a checklist inside task details and copy its contents atomically with tasks.

**Architecture:** A separate task-owned resource with optimistic revision, one controlled UI-kit component, and a web controller. Existing Task DTO stays compatible. Source and copied checklist identities are independent.

**Tech Stack:** Go/PostgreSQL, React/TypeScript, local @task-tracker/ui, Storybook, OpenAPI.

**Spec:** [2026-11-29-task-checklists-design.md](../specs/2026-11-29-task-checklists-design.md).

## Global constraints

- Isolated worktrees under `output/task-checklists-impl-20261129`; preserve original dirty web prototype.
- Start backend from the reviewed copy-unassigned commit B (descendant 27ee2470), web from its reviewed W (descendant 90b0a3a6). Root records B/W before edits. UI starts c09eaef2. Keep the assignee fallback and deletion-menu/generation fixes.
- Copy text/order/checked with new item IDs, initial revision 1 if nonempty, else 0. Every copied task remains unassigned. Never modify sources.
- One list, at most 100 items, each trimmed single-line text 1–500 Unicode code points. Revision is a decimal string in JSON.
- No new test files/coverage/full suites. Use dedicated synthetic DB, two accounts, actual API/browser, build/type/spec checks and independent review.
- New migration only; verify backup and production migration inventory before application. Never enable demo seed/dev sessions or expose private environment/source captures.

## Review focus

1. Missing/changed access, wrong task/item/workspace and PAT scope must not expose or mutate another checklist.
2. Concurrent edits, reorders and delayed responses must not overwrite newer data or lose active drafts.
3. Batch copy and project deletion must remain atomic, preserve surviving copies, and keep workspace users.
4. Old task/history clients must not fail on new fields/events; no checklist text in events/analytics.
5. Pending/error states, keyboard Escape/focus and 320px/mobile keyboard must remain usable.

## Task 1: Backend resource, copy and contract

**Owner:** backend Terra agent. **Files:** new migration after 0020, `api/internal/tasks/checklist.go`, `checklist_handler.go`, task history/types if needed, `copy.go`, `httpapi/router.go`, `contracts/openapi.yaml`, CHANGELOG.

**Interface:**

- `GET /api/tasks/{id}/checklist` → 200 Checklist.
- `POST /api/tasks/{id}/checklist/items` `{id,text,expectedRevision}` → 201 Checklist. Stable client UUID; identical retry returns current snapshot without another insert/event.
- `PATCH /api/tasks/{id}/checklist/items/{itemId}` `{expectedRevision, text}` or `{expectedRevision, checked}` → 200 Checklist; exactly one mutable field.
- `DELETE .../items/{itemId}` JSON `{expectedRevision}` → 200 Checklist.
- `PATCH .../checklist/order` `{expectedRevision,itemIds}` → 200 Checklist; IDs form the exact current set, no duplicates.
- Errors: 400 invalid/limit input, 401/403 existing auth semantics, 404 inaccessible parent/item, 409 revision/write conflict, 413 body limit. Cap body at 64KiB, reject unknown fields and trailing JSON.
- Event `task.checklist.updated.v1`: taskId/taskKey/revision/action/itemId/checked only, post-commit publication. History opt-in `includeChecklist=true` filters before pagination.

- [ ] Read spec/current B; send exact interface/handoff to frontend owner before coding divergent DTOs.
- [ ] Implement migration/invariants and parent-first transactional CRUD; snapshot read is consistent. Keep revision and items synchronized; no-op writes do not emit events.
- [ ] Extend Copy inside the existing transaction and source locks; add item copies and initial revision; source/assignee rule stays intact.
- [ ] Extend routes/OpenAPI/history and run build/vet/structural OAS validation. Record existing test expectations impacted; do not run suites.
- [ ] Functionally exercise CRUD/no-op/limits/two-user 409/access/CSRF/PAT, copy rollback and cascade on isolated PostgreSQL; report real observations and stop own processes only.
- [ ] Freeze exact source + manifest for independent review. Commit only reviewed files after corrections.

## Task 2: UI kit and task details

**Owner:** frontend Terra agent. **Files:** `ui-kit/src/checklist.tsx`, export, styles, story and catalog; `web/src/api/checklist.ts`, `features/tasks/TaskChecklist.tsx`/controller, `TaskDetailDialogA.tsx`, realtime/history adapters, affected parent subscriptions, i18n, CopyTasksDialog and changelog.

**Interface:** Agree exported controlled `Checklist`/item/props with reviewer, including items, readOnly/busy/error, drafts and callbacks for add/edit/check/delete/reorder. UI kit owns controls/focus; web owns revision, HTTP and authorization.

- [ ] Build kit component with empty/progress/edit/pending/error/conflict/read-only states and explicit confirmation. Export it, add separate story and Docs/Overview/catalog. Do not implement app-side duplicate controls.
- [ ] Implement runtime Checklist parser and JSON DELETE response without breaking existing callers. One serialized mutation queue uses the latest accepted revision; preserve stable add UUID on retry.
- [ ] Add block below description. Preserve drafts on refresh/errors; ignore older snapshots and old-task/workspace completions. Distinguish deleted/inaccessible from empty.
- [ ] Integrate safe history/realtime invalidation and focus/reconnect/visible polling; successful writes refresh canonical data and parent UI without waiting for WS.
- [ ] Explain copying checked state and always-unassigned task in CopyTasksDialog. Check creation, cancellation, Escape, focus return, reorder, confirmation and 320/390/1440 browser scenarios with actual API.
- [ ] Build kit/types/Storybook/web; inspect the changed standalone story (not just Overview), freeze exact diff for independent review and commit reviewed files.

## Task 3: Joint functional acceptance and release

**Owner:** root + Sol reviewer; developers address concrete findings.

- [ ] Assemble reviewed B/U/W plus current landing (including API-auth UX), regenerate API reference from exact new contract. Record clean source SHAs and artifact hashes.
- [ ] Browser → actual API → isolated DB: add/check/edit/order/delete/reload, mixed text, network loss, two tabs/users, task switch, scope denial, source/copy states and project cascade. Probe migration from the currently deployed schema and preserve unrelated data.
- [ ] Verify independent code/artifact/release review, exact image startup/health before apply, complete backup and actual production migration checksums. Prepare scoped API/web/landing apply and rollback; workers/other services unchanged unless a concrete dependency requires otherwise.
- [ ] Apply only the new reviewed migration using built artifact after verified backup; runtime seed/dev disabled. Do not copy raw secrets or user data into artifacts.
- [ ] Verify published hashes/resources/auth gates and an explicitly isolated acceptance workspace if needed. Remove only own test fixtures/processes/DB/network and document remaining limitations.
- [ ] Final report distinguishes commits, publication and functional evidence. Retain schema/data on application rollback and block old-copy writers if rollback is needed.
