# Project Cycles Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Deliver project-owned cycles with deliberate planning, durable scope evidence, strict completion and separate management permission.

**Architecture:** Keep `tasks.cycle_id` authoritative for live membership; persist baseline, journal and immutable outcome separately. Shared transactional policy protects cycle and task entry points. Focused React features consume backend-owned contracts.

**Tech Stack:** Go 1.23, PostgreSQL, React/TypeScript, local `@task-tracker/ui`.

**Spec:** [Current design](../specs/2026-11-29-project-cycles-design.md); [requirements](../../../user-requirements.md), [analysis](../../../analysis.md), [permissions](../../../permissions-analysis.md), [builder check](../../../builder-check.md).

## Global Constraints

- «Никаких новых автоматических tests/suites по указанию пользователя.» No new test files, suites or coverage; functional acceptance replaces TDD.
- «Даты сами не меняют состояние.» Multiple active cycles remain allowed; one current cycle per task.
- «Копии сейчас создаются без цикла и исполнителя: поведение сохраняем.» Checklists still copy.
- «Отсутствие поля ничего не меняет; null — явное снятие.» Applies to task PATCH `cycleId`.
- «Нулевой/неизвестный знаменатель показываем явно, не как 100%.» Baseline/outcome never reconstructed as historical fact.
- Execution override: Claude CLI configured `qwen3.8-flash` develops; independent `gpt-6.1-sol`, xhigh reviews; corrections return to that same Claude developer. No execution-method question or alternate developer.
- Root alone handles isolation, dependencies, QA runtime and release. Preserve original dirty `web`; use pinned source below. No agent SSH/deploy/production access. No commits before Root GO.
- User-directed implementation begins only after Root checks this plan and records rulings; reviewers/planners themselves write no product code.

## Review Focus

1. Concurrent complete/reopen-task, workflow changes and start/scope edits serialize; snapshots never use stale done/scope data (Tasks 1, 3, 4).
2. Revocation, mixed-project requests and scoped PATs never expose counts, history or events outside current access (Tasks 2, 5).
3. Removed/moved/deleted tasks and legacy unknown baselines never manufacture plan completion or mutable historical outcomes (Tasks 3, 4).
4. Late responses, lost mutation responses and workspace changes preserve drafts without replaying mutations or reviving stale permissions (Task 6).
5. Cyrillic/mixed names, legacy keys, empty scopes and narrow keyboard-operated dialogs remain usable without misleading percentages (Tasks 3, 6).

---

## Execution contract

Paths below are relative to Root-prepared sibling checkouts `backend/`, `web/`, `ui-kit/`, `landing/`, `docs/`. Source inspected: `output/skillmad-integration-20261129`, B `5290bab`, W `70c8594`, U `df1051b`, L `4e191d3`; docs working design is authoritative. Root verifies full SHAs/instructions before execution; old analysis proposals yield to current design and this plan's explicit choices.

**Gate G, mandatory after every task:** Claude supplies code/diff and relevant checks → Root/Sol source review → same Claude corrects findings and repeats affected checks → Root runs isolated functional acceptance → Root records pass before next task. Relevant commands, each independently successful: API `go build ./...`, `go vet ./...`; web `npx tsc -b`, `npm run build`; changed kit `npm run typecheck`, `npm run build`, `npm run build-storybook`. Existing targeted tests may run; no new tests/suites. No dependency installation or runtime provisioning by Claude. Final commits/release require separate Root GO.

## Shared contract (Tasks 1–6)

Use JSON camelCase, UUID identifiers, ISO dates and UTC timestamps. Revisions and numeric cycle numbers are JSON-safe integers (0..9007199254740991; numbers positive); reject invalid/overflow values without partial writes. Retain existing DTO fields and envelopes. Add these exact types in `backend/api/internal/cycles/types.go` and mirror in `web/src/features/cycles/cycleTypes.ts`:

```ts
type Metrics = { planTotal:number|null; planDone:number|null;
  currentTotal:number; currentDone:number; remaining:number;
  added:number|null; removed:number|null; byStatus:{key:string;count:number}[] };
type TaskRef = { reference:string; task:{id:string;key:string;title:string;status:string}|null;
  done:boolean|null };
type Outcome = { capturedAt:string; revision:number; metrics:Metrics;
  tasks:TaskRef[]; emptyReason:'all_transferred'|'scope_empty'|null };
type HistoryEntry = { id:string; revision:number; at:string; actorId:string|null;
  kind:'scope'|'workflow'|'started'|'completed'|'archived'|'baseline_adopted';
  reason:string|null; changes:{task:TaskRef;fromCycleId:string|null;toCycleId:string|null;
  operation:'assign'|'remove'|'transfer'|'delete'|'move'}[];
  workflowChanges:{key:string;wasDone:boolean;isDone:boolean}[] };
type Detail = { cycle:CycleDTO; current:TaskRef[]; baseline:TaskRef[]|null;
  outcome:Outcome|null };
type ListFilter = { projectId?:string; bucket?:'all'|'open'|'completed'; q?:string };
type ListResult = { cycles:CycleDTO[]; counts:{open:number;completed:number} };
```

`CycleDTO` adds `number:number|null`, `revision:number`, `canManageCycles:boolean`, `baselineState:'pending'|'start'|'adopted'|'unknown'`, `baselineCapturedAt:string|null`, `startedAt/completedAt/archivedAt:string|null`, `outcomeState:'pending'|'frozen'|'unknown'`, `metrics:Metrics|null`. Historical references use stable opaque row UUIDs; inaccessible/deleted/moved tasks return `task:null,done:null`, never identifiers/titles/status from another project. Aggregate frozen metrics remain available to cycle readers.

New route identifiers are cycle UUIDs. Choose exact contracts:

| Route | Request → response |
| --- | --- |
| `GET /api/cycles` | `projectId?`, `bucket=all\|open\|completed` (absent=`all`, legacy compatibility), `q?` → `{cycles:CycleDTO[],counts:{open:number,completed:number}}`; counts honor project/q/ACL, ignore bucket. |
| `POST /api/cycles` | Existing `{projectId,name,goal,startsOn,endsOn,key?,status?}` → raw CycleDTO, 201; status omitted/planned only. |
| `GET /api/cycles/{id}` | → Detail. |
| `PATCH /api/cycles/{id}` | `{expectedRevision,name?,goal?,startsOn?,endsOn?}` → raw CycleDTO; project/key/status immutable. |
| `DELETE /api/cycles/{id}` | JSON `{expectedRevision}` → 204; never-started planned only. |
| `POST /api/cycles/{id}/{start,complete,archive,adopt-baseline}` | `{expectedRevision}` → raw CycleDTO. |
| `PATCH /api/cycles/{id}/scope` | `{expectedRevision,addTaskIds:string[],removeTaskIds:string[],sourceRevisions:Record<string,number>,reason?:string}` → raw CycleDTO. |
| `POST /api/cycles/{id}/transfer-unfinished` | `{expectedRevision,destinationCycleId,destinationExpectedRevision,reason?:string}` → `{source:CycleDTO,destination:CycleDTO,movedTaskIds:string[]}`. |
| `GET /api/cycles/{id}/history` | `cursor?`, `limit?` (50/default, 200/max) → `{entries:HistoryEntry[],nextCursor:string|null}`; opaque `(revision,id)` cursor. |

Scope requests contain 1–100 distinct, nonoverlapping task IDs; `sourceRevisions` explicitly confirms every other linked source cycle. Missing source confirmation: 409 `cycle_transfer_required`; never silently steal tasks. Transfer-unfinished always moves **all** current unfinished tasks atomically, without the 100-ID cap. No automatic completion/creation follows.

Errors on new cycle operations and cycle-policy failures: `{error:{code:string,message:string,remainingCount?:number,currentRevision?:number}}`. Use 400 `invalid_cycle_request`; 401 `session_required`; 403 `cycle_manage_forbidden`; 404 `cycle_not_found`/`task_not_found` for invisible objects; 409 `cycle_revision_conflict`, `cycle_state_conflict`, `cycle_empty`, `cycle_incomplete`, `workflow_done_required`, `cycle_key_conflict`. `cycle_incomplete` includes `remainingCount`. Existing unrelated task errors retain their format.

### Root implementation clarifications (Task 1 review)

- Use READ COMMITTED with the shared transaction advisory lock; authorization statements after waiting must read fresh membership/grants/token state. Evaluate expiry at the post-lock statement time, not transaction-start time. Definitive server40001/40P01 aborts may retry even at COMMIT; uncertain outcomes never retry.
- Live revisions/events include planned and active. Only the uniform cycle.updated/cycle.updated.v1 minimal payload is emitted. Status/workflow changes never mutate closed outcomes.
- RecordScope validates pre-change task links and must run before the task mutation SQL inside the same transaction. Generic authorized detach/reassign may leave a closed source; only the destination must be open. The edited target of cycle scope/metadata routes itself stays planned/active.
- New audit request_id is nullable, server-generated correlation only. Additional populated CycleDTO fields land in Task3 alongside their readers. JSON-safe revision guard is shared by all bump paths.

### Task 1: Durable data and transaction boundary

**Files:** create `backend/api/internal/db/migrations/0023_project_cycle_planning.sql`, `backend/api/internal/cyclepolicy/{transaction,scope}.go`, `backend/api/internal/cycles/types.go`. Modify cycles/repository.go only to move existing DTO declarations to types.go without duplicates; behavior wiring belongs to later tasks.

**Interfaces:** `cyclepolicy.Lock(ctx context.Context,tx *sql.Tx,workspaceID string) error`; `RequireManage(ctx,tx,workspaceID,projectID) error`; `CheckScope(ctx,tx,workspaceID,changes []ScopeChange) error`; `RecordScope(ctx,tx,workspaceID,changes []ScopeChange,reason string) ([]Notice,error)`. Parameter abbreviations: ctx=`context.Context`, tx=`*sql.Tx`, IDs=`string`. `ScopeChange={TaskID,ProjectID string;From,To *string;Kind string}`; Kind=`assign|remove|transfer|delete|move`. `Notice={EventID,ProjectID,CycleID string;Revision int64}`. Writer contexts carry verified CurrentUser via projectaccess.WithUser; missing actor fails closed. Also export RecordStatus(ctx context.Context,tx *sql.Tx,workspaceID,taskID string) ([]Notice,error) for actual linked status changes without management permission, and RecordWorkflow(ctx context.Context,tx *sql.Tx,workspaceID,projectID string,changes []WorkflowChange) ([]Notice,error), where WorkflowChange={Key string;WasDone,IsDone bool}. Status touches increment a live cycle revision/event only; workflow changes also append workflow history. Neither modifies frozen outcomes.

- [x] Add cycle revision/lifecycle/baseline timestamps/state, project-scoped monotonic counter/new nullable number, durable `cycle_task_references` (unique cycle/task with a random persistent public reference UUID, no task FK), `cycle_baseline_tasks`, `cycle_scope_history`, `cycle_outcomes`, explicit `project_cycle_managers`, independent `cycle_permission_audit`. Initialize revision=1, existing planned baseline=pending, others=unknown; old closed outcome=unknown, others=pending. History/snapshot task IDs have no task FK; project deletion cascades cycle evidence, permission audit survives project deletion without text/secrets. Grant FK targets project membership and cascades revocation.
- [x] Add cycle composite uniqueness `(workspace_id,project_id,id)` and deferred NO ACTION task FK matching all three alongside existing cycle_id SET NULL FK. Preflight invalid links; migration fails without silently repairing them. Preserve IDs/keys/applied migrations. New generated key=`<projectKey>-C<number>`; allocate from projects.next_cycle_number under the workspace transaction lock, never reuse a committed number after draft deletion, and skip occupied legacy keys. Add UNIQUE(project_id,number); keep legacy number null and keys unchanged. Do not introduce a service-wide activity counter.
- [x] Choose one workspace transaction advisory lock, `hashtextextended('cycle-policy:'+workspaceID,0)`, before existing row locks on every affected writer. Re-read actor membership/role/access/token scope after locking. Serialize status/scope/workflow/grant/member/project/workspace-deletion writers; retry whole transaction at most three attempts for SQLSTATE 40001/40P01, then 409 revision conflict. Never retry a committed/uncertain response.
- [x] Root acceptance: isolated migration/restore, invalid-link rejection, history survives task deletion; competing transactions wait before task locks. Apply G.

### Task 2: Project capability and member grants

**Files:** modify backend `api/internal/{projectaccess/access.go,projects/repository.go,team/repository.go,team/handler.go,httpapi/router.go}`; create `team/cycle_grants.go`; mirror web `api/{team,projects}.ts`, `features/projects/projectTypes.ts`. Update existing OpenAPI Project/TeamMember/UpdateMember schemas for these additive fields and owner-only grant input in this task.

**Interfaces:** add `canManageCycles:boolean` to ProjectDTO; Member adds `cycleManagerProjectIds:string[]`; existing `PATCH /api/team/members/{id}` adds optional `cycleManagerProjectIds:string[]` and retains response/status. `UpdateMemberInput` uses presence-aware optional array, never null. Add optional expectedWorkspaceId UUID on member PATCH: if supplied and not the verified current workspace, return409 workspace_changed before writes; omission preserves old clients. New grant UI supplies it. CycleDTO capability uses identical policy.

- [x] Implement chosen defaults: owner/all workspace projects; lead/accessibly assigned projects; developer/explicit grant only. Existing task permissions still apply. Cookie+CSRF owner alone changes explicit grants; PAT forbidden. Grants must be subset of subject projectIds. Omission preserves retained grants; access/member removal revokes, rejoin does not restore. Replace membership delete/reinsert with a difference update preserving retained grants.
- [x] Use Task 1 lock for grants, membership/role/access edits; recheck actor inside transaction and audit explicit/implicit changes with actor, subject, project, before/after, timestamp, request ID. Never infer capability from project ownership or cache it in sessions/tokens.
- [x] Root acceptance: owner, accessible lead, ordinary developer, grant/revoke/rejoin; lead cannot submit grant field; removed access wins against waiting mutation. Apply G.

### Task 3: Cycle reads, lifecycle, scope and outcomes

**Files:** modify backend `api/internal/cycles/{repository,handler}.go`, `httpapi/router.go`, `cmd/api/main.go`; create `cycles/{service,lifecycle,scope,metrics,history}.go`; modify `contracts/openapi.yaml`. Minimal exported wrappers around existing cyclepolicy revision/event helpers may be added if required for reuse; retain their behavior. Root legacy-reference clarification: append0024_cycle_task_references.sql (keep0023unchanged) to backfill opaque references for valid existing links and add deferred tasks(cycle_id,id) reference FK; no task-ID fallback in reads. Metadata only, no historical snapshot fabrication.

**Interfaces:** `NewService(db *sql.DB,publisher EventPublisher) Service`; EventPublisher uses existing realtime Publish signature. Service methods prefix `(ctx context.Context,workspaceID string,...)`: `ListFiltered(filter ListFilter)(ListResult,error)`, `Create(input CreateCycleInput)(CycleDTO,error)`, `Detail(id string)(Detail,error)`, `Update(id string,input UpdateInput)(CycleDTO,error)`, `Transition(id,action string,input RevisionInput)(CycleDTO,error)`, `ChangeScope(id string,input ScopeInput)(CycleDTO,error)`, `TransferUnfinished(id string,input TransferInput)(TransferResult,error)`, `History(id,cursor string,limit int)(HistoryPage,error)`, `DeleteDraft(id string,input RevisionInput) error`. Inputs/results follow route table; retain old List/Reader/NewRepository adapters; handler uses Service for mutations.

- [x] Implement ACL/PAT intersection for every read/write, including existing Create gap. Replace owner/lead CanUpdateTasks gate with manage_cycles; PAT requires existing tasks:read-or-write for reads, tasks:write for writes; no new scope. Search case-insensitively by literal name/key substring or exact numeric number; escape LIKE wildcards. Preserve provided legacy POST key; trim nonempty name/key, dates valid with end≥start, reason≤500 characters. Scope mismatch fails atomically.
- [x] Start planned→active requires nonempty valid live scope and effective workflow with done category; freeze P once. Complete active→completed only. Adopt-baseline only legacy active/unknown, captures today's P with date and `adopted`, never invented original. Metadata/ChangeScope target planned/active only. Completed→archive only; no reopening. DeleteDraft detaches tasks transactionally.
- [x] Compute S from nondeleted same-project/workspace links, C from effective category=done: planDone=|C∩P|, planTotal=|P|; currentDone=|C|, currentTotal=|S|, remaining=|S−C|, added=|S−P|, removed=|P−S|. Unknown/pending P gives null plan/delta metrics. Complete checks current S under Task 1 lock; any remaining task gives `cycle_incomplete`, otherwise freeze membership/status/metrics together. Empty scope never 100%; use all_transferred only with supporting transfer history, otherwise scope_empty.
- [x] Destination assignment planned/active only; closed sources may lose current links through authorized task operations without rewriting outcome. Transfer requires active source, distinct same-project destination, both revisions/rights; preserve task IDs/status/assignee/checklists. Every actual scope change journals actor/time/reason and increments affected revisions once; scope endpoints also append existing task.updated.v1 cycle-change events. Redact inaccessible fromCycleId/toCycleId as well as TaskRef.task on history projection. Closed metrics/current list come solely from snapshot; old completed/archived remain outcome unknown, `metrics:null,current:[]`; legacy count fields may retain live counts for compatibility but new UI ignores them.
- [x] Root acceptance: 10 planned/6 done/+2/−1 yields plan6/10,current6/11; remove/return history; strict incomplete conflict, all-remaining transfer then separate complete, frozen outcome after reopen/move/delete, unknown legacy, key/name/number combined filters. Apply G.

### Task 4: Task paths and done-category configuration

**Files:** backend `api/internal/tasks/{repository,handler,move,delete_batch,history}.go`, `projects/{statuses,delete}.go`, `workspaces/repository.go` for workspace deletion, `contracts/{openapi.yaml,task.schema.json}` where affected; web `api/projects.ts`, existing status editor in `App.tsx`, task types/parsers.

**Interfaces:** StatusDTO adds `isDone:boolean`; StatusInput adds optional `isDone:*bool` in Go / `isDone?:boolean` in TS. Existing statuses route/envelope unchanged.

- [x] Route actual task cycle changes, linked single/bulk deletion and cross-project move through CheckScope/RecordScope in their existing transaction. Require management on every affected linked project plus existing task ACL; unauthorized mixed operations roll back entirely. Omitted/no-op cycleId changes require no new permission. Unlinked ordinary task operations retain policy; copies stay cycleNULL/assigneeNULL with copied checklist; create still has no cycleId. Project/workspace deletion takes the shared lock before existing row locks and keeps existing authority/cascade, never gaining authority from cycle grant.
- [x] Lock before status/scope row access; linked status changes call RecordStatus and category edits call RecordWorkflow; ordinary status changes do not require manage_cycles. Do not duplicate journal/event SQL in task/project modules. Preserve task history and move freshness/confirmation. Match cycle joins by project/workspace on task reads; redact historical references. Frozen outcomes remain untouched.
- [x] Effective workflow category=done drives readiness; never labels/terminal/checklists. Omitted isDone preserves existing category, new status defaults false; true sets done, explicit false on done sets active, other categories remain. Keep terminal flags unchanged. Retain default-workflow cloning; ACL/PAT-safe status GET; existing administrative cookie-only PATCH checks current project access. Workflow changes journal/increment affected live cycles under the shared lock.
- [x] Root acceptance: custom done checkbox/rename/order/old PATCH, no-done start rejection, concurrent complete versus reopen/workflow edit, linked/unlinked delete/move/copy including mixed bulk. Apply G.

### Task 5: Realtime and historical privacy

**Files:** backend `cycles` publisher wiring, `api/internal/{events/replay.go,realtime/handler.go,projects/delete.go}`, `cmd/api/main.go`; web `api/realtime.ts`.

**Interfaces:** event `cycle.updated`, aggregate `cycle`, payloadVersion=`cycle.updated.v1`, payload `{cycleId,projectId,revision}`; reuse Notice for publication only after commit.

- [x] Append event/journal/revision atomically; notification/publication failure after commit cannot turn success into mutation failure. Extend replay cycle aggregate joins with current membership and PAT project/team scopes; preserve other aggregate branches and 30-day replay window. Durable history is independent of replay retention. Socket filtering rechecks current membership including former owners; never broadcast missing-project cycle messages.
- [x] Keep payloads free of task text, reasons, metrics and secrets; authorized clients refetch. Grant/revoke UI refetches capabilities; revoked clients clear data on 403/404 and refetch on focus/reconnect. Project deletion cleans cycle events/evidence while independent permission audit remains.
- [x] Root acceptance: two accounts, project/team/workspace scoped PAT, hidden search/tab counts, placeholder/history and revoked live socket/replay. Apply G.

### Task 6: Focused web features

**Files:** create `web/src/features/cycles/{CyclesPage,CycleDetailPage,CycleEditorDialog,CycleScopeDialog,CycleTransferDialog}.tsx`, `useCycles.ts`, `cycles.css`; modify `api/cycles.ts`, `App.tsx`, `shell/{TeamPage,WorkspaceShell}.tsx`, `features/tasks/{TaskDetailDialogA,TaskDrawer,TaskProperties}.tsx`, `i18n.ts`.

**Interfaces:** `CyclesPage({projectId?:string})`, `CycleDetailPage({cycleId:string})`; preserve `listCycles():Promise<CycleDTO[]>`; add `listCyclesPage(filter:ListFilter):Promise<ListResult>`. Other API method names/parameters mirror Service (without ctx/workspaceID); Create uses existing CreateCycleInput. Validate DTOs at runtime. Hook keys include workspace generation, project/filter/cycle and request generation.

- [x] Parse `/projects/{slug}/cycles/{id}`, `/projects/{slug}/cycles`, `/cycles/{id}` before broad project routing; keep App limited to wiring. Project entry plus workspace overview; URL `bucket=open|completed&q=&projectId=` combined; default Open=planned/active, Completed=completed/archived with archive badge. Show loading/error/no-access/empty/no-match distinctly.
- [x] Use kit Tabs/SearchField/Select/MultiSelect/Dialog/DatePicker/Checkbox/Progress/MetricCard/IssueRow. Explicit searchable task picker; ordinary project/destination lists without search. Implement editor, prestart planning, explicit cross-cycle confirmation, live metrics/status distribution/history, strict complete conflict and transfer count/destination confirmation. Legacy unknown/adopted dates and empty/frozen results receive explicit labels.
- [x] Guard management controls from server capability (absent=false), retain ordinary status controls. Owner-only member grant picker uses accessible selected projects. Add isDone Checkbox to existing status editor; preserve field through reorder/rename. Drafts survive 409; refresh before deliberate retry. Unknown/lost response triggers refetch, never automatic mutation replay; abort/ignore stale requests and reset data/drafts on workspace changes. Refetch cycles after task/scope/workflow events and reconnect.
- [x] Existing kit exports suffice at Udf1051b; if a general state is missing, first extend focused kit source/export/catalog and individual story, then consume. Verify `.tt-theme`/stylesheet. Root acceptance: 320/390px, keyboard/Escape/focus, Cyrillic/Latin/mixed search, both tabs/filter conjunction, two accounts, late responses/workspace switch, refresh and revoked controls; changed individual story plus Docs/Overview if kit changes. Apply G. (Kit extended at U60bf260: NavRow + panel class contracts with individual stories; Root accepted with three correction rounds.)

### Task 7: Acceptance evidence and Root release handoff

**Files:** repository changelogs, backend `contracts/openapi.yaml`, `infra/deploy/runbook.md`; docs glossary/cycle documentation and acceptance record; landing generated reference from its existing build scripts.

- [x] Root verifies all five Review Focus cases and Tasks 1–6 acceptance with isolated owned data, including API/PAT and concurrent requests. Record exact checks/results/remaining issues; run relevant G checks for changed modules, structural OAS validation and `npm run typecheck:api`, `npm run build:api` in landing against exact backend contract. Preserve SkillMad and bulk-delete APIs. No new tests/suites.
- [x] Root prepares read-only legacy inventory (invalid links, empty/soft-deleted-only scopes), verified backup/isolated restore, disk/inode preflight, exact candidate SHAs including required admin sibling. Ambiguous data stops release; no silent reassignment. Applied migration stays immutable; prohibit automatic rollback to an old writer unable to journal scope. Document forward-fix/recovery, flags seed/dev-auth=false, required services only, published API/UI/assets/auth smoke and cleanup of owned QA data. Initial implementation Claude/Qwen; final fixes and artifact preparation Terra 6.1 per later user instruction; Root owns review/release.
- [x] Whole-source Root/Sol review → corrections → affected functional QA. Initial implementation Claude/Qwen; final fixes and artifact preparation Terra 6.1 per later user instruction; Root owns review/release. Root GO precedes any commit/push/release. Acceptance is complete only when all required gates pass; report unperformed release separately.

**Self-review:** Current spec sections map to Tasks 1–7; five Review Focus cases have functional owners. Shared names/routes/DTOs, lifecycle exceptions, grant omission/revocation, legacy compatibility and execution restrictions checked. No critical unresolved product choice remains; proposed role defaults are explicitly selected here, and linked-task delete/move management is the stated conservative enforcement.
