# SkillMad → Allown: concrete additive API contract

> Implementation specification: the 2026-11-29 user instruction authorizes implementation in separate worktrees. Historical statements below about a future handoff or lack of implementation describe the original agreement, not the current authorization or release status. This feature is not yet published.

Status: design and analysis only, 2026-11-29. Handoff for root, then t98. This document specifies a separate future implementation; it does not authorize or claim implementation/publication. Only this document is created. No product code, agents, tests, fixtures, SSH, servers, commits, rebases or deployment work are part of this task.

## Verified baseline and boundaries

Read root `AGENTS.md`, `docs/product/repository-workflow.md`, the repository instructions under `output/workspace-features-20261129/`, `output/bulk-task-delete-20261129/skillmad-contract-handoff.md`, and the subsequently supplied `output/skillmad-integration-20261129/ROOT-OWNER-MODE.md`. The latter fixes the first SkillMad provider mode as **owner-only**. The workspace root is not a Git repository. The four published-baseline checkouts are clean locally:

| Repository under `output/workspace-features-20261129/` | Verified HEAD |
| --- | --- |
| backend | `951a902f4963a791722d320ef96a002d586812c8` |
| web | `84c30ecdfc211d0f6ea40c348bcdd59962497c5c` |
| ui-kit | `df1051b4b5884d4de8326ec3ae6f736da741c1a8` |
| landing | `4e191d31c45d9d5542d084b7fd655c6d3d808532` |

Publication attribution comes from the supplied handoff; this analysis inspected those local sources, without contacting production. API base: `https://allown.ru/api/`; documentation: `https://allown.ru/docs/api/`; bundled OAS 3.1: `https://allown.ru/docs/api/openapi.json`. Baseline OAS has 75 operations. This proposal adds no route and no operation.

`output/bulk-task-delete-20261129/` is root's separate active task. Its handoff is read-only input. Do not mix changes, branches, rebases or release claims with that task.

Existing facts:

- `auth/session.go`: `CurrentUser.Token` has `json:"-"`. Session returns only `{user}`; token resolution already supplies token workspace, scopes, team/project restrictions and the owner's **current** membership/role. Invalid, expired or revoked Bearer authentication stops the provider chain, rather than falling back to a cookie.
- `permissions/checker.go`: reads accept `tasks:read` **or** `tasks:write`; writes require `tasks:write`. The only scope strings are those two. No new scope or global PAT scoping fix is required here.
- `projects/handler.go`: create is currently cookie-only, roles `product_owner` or `team_lead`, body `{name, description?}`. The OAS phrase “owner or an administrator” is stale; there is no administrator role in this model.
- `projects/repository.go` and `projectaccess/access.go`: project list has no pagination/LIMIT and returns every project accessible to the actor in the current workspace. Owners access all; **team leads require `project_members` exactly like developers**. The list currently does not apply PAT team/project restrictions. Rejecting restricted PATs in SkillMad avoids that gap for this integration; changing global list scoping is outside this proposal.
- `workspaces/repository.go`: members are `{id, displayName, initials, role}`, without email. `id` is `users.id`, joined through current `workspace_members`. `users.email` is a non-null unique text field. `project_members` contains only workspace/project/user identifiers and a timestamp; it has no per-project role.
- `tasks/repository.go`: `TaskCreatedPayload` really contains `status`; ordinary task creation persists the normalized, saved initial status in `task.created.v1`. `tasks/copy.go` also saves the copied task's actual initial status. `safeHistoryPayload` currently has no `task.created` branch, so history does not export that status.
- Read-only Git history confirms the creation writer already included status at `090012d`, and the update writer included `changes.status.{from,to}` at `f38ad98`. These are writer facts, not proof about every persisted event. Migrations through `0022` do not reconstruct missing event status values; `0019` backfills task creator, and `0020` adds the history index, not history payloads. Legacy/imported/manually recorded events may still be incomplete.

## 1. PAT identity and provider acceptance

The generic additive API supports an existing workspace-bound PAT owned by a current `product_owner` or `team_lead`, with **both** `tasks:read` and `tasks:write`, and with both `teamId` and `projectId` unset. The first SkillMad provider accepts **only `product_owner`**, as agreed in `ROOT-OWNER-MODE.md`, to guarantee all-workspace visibility. Token creation/management stays cookie-only and unchanged. No OAuth, new scope, expiry feature, token secret retrieval or workspace switching is added.

Extend **GET `/api/auth/session`** with optional top-level `tokenContext`. Choose this over a new endpoint: the authenticated token context already exists, session already supports Bearer, and the cookie response can stay byte-shape compatible. Keep `CurrentUser` and its `Token` serialization unchanged; build an explicit safe response DTO.

Bearer 200 example, using documentation-only identities:

```json
{
  "user": {
    "id": "11111111-1111-4111-8111-111111111111",
    "email": "owner@example.invalid",
    "displayName": "Workspace Owner",
    "initials": "WO",
    "workspaceId": "22222222-2222-4222-8222-222222222222",
    "role": "product_owner"
  },
  "tokenContext": {
    "workspaceId": "22222222-2222-4222-8222-222222222222",
    "scopes": ["tasks:read", "tasks:write"],
    "teamId": null,
    "projectId": null,
    "capabilities": {
      "canCreateProjects": true,
      "allWorkspaceProjects": true
    }
  }
}
```

Exact field contract:

| Field | Type / rule |
| --- | --- |
| `tokenContext` | Object present only for authenticated PAT requests; omitted for cookie sessions, including users without a workspace. Optional in `Session` schema. |
| `workspaceId` | Required UUID, from resolved `TokenAccess.WorkspaceID`; must equal `user.workspaceId`. Never obtained from a caller-selected workspace parameter or configuration fallback. |
| `scopes` | Required string array of the persisted, authenticated scopes; accepted values remain `tasks:read`, `tasks:write`. Clients compare as a set, without relying on order. |
| `teamId`, `projectId` | Required UUID-or-null values. Null means no corresponding restriction. Never hide a non-null restriction or infer “workspace-wide” from only one null field. |
| `capabilities.canCreateProjects` | Required boolean. True iff current role is owner/lead, workspace equality is valid and nonempty, both restrictions are null, and PAT has `tasks:write`. Exactly the new endpoint authorization predicate, not a promise that every possible body will validate. |
| `capabilities.allWorkspaceProjects` | Required boolean. True iff workspace equality is valid/nonempty, actor is `product_owner`, restrictions are both null, and PAT has a read-capable scope (`tasks:read` or `tasks:write`). It means the current ACL guarantees all current workspace projects. False means that guarantee is absent, even if a lead happens to belong to every project today. It is a capability, **not a new scope**, and does not broaden ACL. |

Token ID is deliberately omitted for the minimal contract. No raw secret, hash, token prefix, cookie, CSRF value or other token's metadata is returned. The existing `user.email` remains the authenticated user's email; the roster email rule below concerns other members. Return `Cache-Control: no-store` for the context response. Existing invalid/revoked/expired credentials remain 401. Session introspection itself does not newly require both scopes: an authentic read-only or restricted PAT receives its honest context, with `canCreateProjects: false` as appropriate.

SkillMad's connect/provider guard must require all of:

1. New `tokenContext` exists; its workspace equals `user.workspaceId` and the workspace selected for this connection.
2. Current role is **`product_owner`**; both required scopes exist; both restrictions are exactly null.
3. `canCreateProjects === true` for this provider, which needs project creation.
4. `allWorkspaceProjects === true`, because this provider promises all-workspace synchronization.

**Decision for root/t98:** the scope/unrestricted-token guard alone is insufficient for an all-workspace provider. The agreed first SkillMad mode requires an **owner PAT** and rejects lead PATs at connection time. Generic Allown management/create APIs still support a lead PAT under the rules below; its project list remains limited to the actor's memberships. Do not grant a lead extra memberships or change owner/lead ACL to make a flag true. Missing context on an older server is “integration contract unavailable”, not assumed unrestricted access.

## 2. Existing member linking by email

Extend **GET `/api/workspace/members`** with optional `email` on each existing `WorkspaceMember`. No new listing endpoint or query parameter is needed.

Eligibility to include emails is a server-side conjunction: authenticated PAT; current role owner/lead **in this workspace**; `user.workspaceId === token.workspaceId === resolved workspace`; both `tasks:read` **and** `tasks:write`; `teamId === null`; `projectId === null`.

Eligible 200:

```json
{
  "members": [
    {
      "id": "33333333-3333-4333-8333-333333333333",
      "displayName": "Existing Member",
      "initials": "EM",
      "role": "developer",
      "email": "member@example.invalid"
    }
  ]
}
```

`email` is the existing `users.email` string, required on each member in an eligible response; otherwise the property is **omitted**, not null, empty or masked. Existing roster ordering and fields remain unchanged. Only rows joined to `workspace_members` of the resolved current workspace are returned. No lookup by arbitrary email, pending invitation, global user list, new user creation or workspace membership mutation is introduced. Link the returned email to the returned **user ID**, then use that ID in `memberIds` or task assignment. Do not match on display name/initials or fabricate an account when no member matches.

| Caller | Roster endpoint result | Emails |
| --- | --- | --- |
| Owner/lead, unrestricted PAT, both scopes | Existing 200 list | Included for current-workspace members |
| Owner/lead, read-only or write-only PAT | Existing 200 list | Omitted |
| Owner/lead, either restriction set | Existing 200 list | Omitted |
| Developer PAT, even with both scopes | Existing 200 list if normal read authorization passes | Omitted |
| Cookie session, any existing allowed role | Existing behavior | Omitted, preserving current frontend DTO |
| Role held only in another workspace | No privilege from that role | Never receives that other workspace's roster/email |
| Invalid credentials / no normal read permission | Existing 401 / 403 | No roster |

The presence of `tasks:write` alone still permits ordinary roster reading under existing rules; it does **not** satisfy the stricter email condition. Apply the email gate before querying/projecting email, rather than returning populated internal user records to a generic serializer. Privileged responses use `Cache-Control: no-store`; do not store roster emails or credentials in analytics/logs. No change to team-management or assignee-list email contracts is requested.

## 3. Atomic project creation and access for existing members

Extend **POST `/api/projects`** to accept an unrestricted current-workspace PAT with `tasks:write`, current role `product_owner` or `team_lead`. Both scopes are required by the SkillMad provider, but this generic create endpoint requires only the existing write scope. A read-only PAT, a developer, or a PAT with **either** team/project restriction gets 403 before any project is inserted. Invalid authentication stays 401. Do not infer that `teamId` alone authorizes creation in that team.

Cookie owner/lead authorization and session-bound CSRF validation remain as before. A Bearer request without a session cookie uses the PAT and requires no CSRF token. If a session cookie accompanies the PAT, the existing cookie and session-bound CSRF validation still applies; the cookie must not replace or enlarge the Bearer identity. Keep token resolution precedence and invalid-Bearer behavior unchanged.

Request:

```json
{
  "name": "SkillMad Integration",
  "description": "Tasks coordinated through SkillMad",
  "memberIds": ["33333333-3333-4333-8333-333333333333"]
}
```

Exact input semantics:

- `name`: existing required nonempty string after trim. `description`: existing optional trimmed string. Existing default team, workflow, project key/slug generation and creator-as-owner behavior remain unchanged.
- `memberIds`: new optional, non-null array of UUID strings, default `[]`. Wrong type, null, invalid UUID or any ID that is not a current member of this workspace yields 400 `text/plain`, existing `invalid project payload` error shape. Return the same generic error for nonexistent and foreign-workspace IDs; never disclose which foreign identity exists.
- IDs reference `workspace_members.user_id` / `users.id`, not invitation IDs or membership-row IDs. Normalize UUID identity and deduplicate IDs. The authenticated creator is always a project member exactly once; including their ID again is harmless. Omitted/empty array preserves the current creator-only membership insertion.
- Validate the complete input and the complete set of current workspace members **before any insert**, including default team/workflow creation. In one transaction, lock/revalidate the actor's current workspace membership/role and the selected membership rows against deletion/change, using a consistent ID order. Do not accept the actor's role in a different workspace. Then create the project and insert the union of creator + selected users into `project_members`; read the response and commit. A validation or persistence failure rolls back everything. Use the existing composite membership foreign keys as the final race barrier. No partially created project or partial access grant is allowed.
- These are ordinary project access grants only. Do not change `workspace_members`, roles, workspace owner, user accounts, invitations or memberships in any other existing project. There is no `admin`, per-project role, email input, team-selection field or new membership API in this request.

201 remains the existing **unwrapped `ProjectDTO`**, without `memberIds` or a new response envelope:

```json
{
  "id": "44444444-4444-4444-8444-444444444444",
  "slug": "skillmad-integration",
  "key": "SKI",
  "name": "SkillMad Integration",
  "icon": "S",
  "description": "Tasks coordinated through SkillMad",
  "status": "active",
  "statusLabel": "Active",
  "team": {"id": "55555555-5555-4555-8555-555555555555", "key": "WORK", "name": "Workspace"},
  "owner": {"id": "11111111-1111-4111-8111-111111111111", "displayName": "Workspace Owner", "initials": "WO"},
  "taskCount": 0,
  "updatedAt": "2026-11-29T12:00:00Z"
}
```

Generated key/slug/icon/team values above are illustrative, not client-controlled or fixed outputs. Storage failure remains 500. Deterministic naming is handled externally by SkillMad. This change adds no `externalKey` or idempotency feature: after an ambiguous network failure, do not blindly retry a create and assume deduplication by name.

## 4. Initial status and honest status-history completeness

Choose two additive **page-level** properties on **GET `/api/tasks/{id}/history`**: `initialStatus: string | null`, `statusHistoryComplete: boolean`. New servers return both on **every** successful page, including empty pages. Preserve every existing event property, the event filter, `includeChecklist`, cursor encoding, `nextCursor` semantics and ordering. Do not add synthetic `task.created.changes.status` or change `TaskFieldChange.from` / `.to` from strings to null or another type.

Example complete single page; with smaller page sizes the creation event may instead be on a later page and `nextCursor` would be non-null:

```json
{
  "events": [
    {
      "id": "66666666-6666-4666-8666-666666666666",
      "type": "task.updated",
      "actor": null,
      "createdAt": "2026-11-29T12:10:00Z",
      "taskKey": "SKI-1",
      "changedFields": ["status"],
      "changes": {"status": {"from": "in_progress", "to": "done"}}
    },
    {
      "id": "77777777-7777-4777-8777-777777777777",
      "type": "task.created",
      "actor": null,
      "createdAt": "2026-11-29T12:00:00Z",
      "taskKey": "SKI-1"
    }
  ],
  "nextCursor": null,
  "initialStatus": "in_progress",
  "statusHistoryComplete": true
}
```

The existing creation event DTO stays unchanged; its saved payload supplies page-level `initialStatus`. Metadata alone does not supply the creation timestamp; fetch the entire history.

An accessible legacy task with no persisted history returns:

```json
{"events": [], "nextCursor": null, "initialStatus": null, "statusHistoryComplete": false}
```

If a real creation status exists but a later status pair is missing, retain that `initialStatus` and set `statusHistoryComplete` to false; do not discard valid provenance just because another event is incomplete.

Provenance and completeness are normative:

1. Resolve the task and its workspace/PAT/actor ACL using the existing history authorization **before** reading events or metadata. Compute metadata from **all persisted events for this task aggregate in this workspace**, with no cursor/LIMIT restriction. Include status evidence regardless of `includeChecklist`. Page size and cursor never change the answer for an unchanged stream.
2. `initialStatus` is the exact nonempty JSON string stored at top-level `payload.status` of the sole supported `task.created` event (`task.created.v1`). Do not trim, translate or validate it against today's workflow. Missing/null/non-string/empty status, unsupported creation payload version, zero or multiple creation events gives `initialStatus: null`. Even when that value is available, unrelated missing update evidence can still make the history incomplete.
3. `statusHistoryComplete` is true only when that unique creation event supplies initial status and the entire persisted stream can be interpreted without a status gap. In ascending `(created_at, id)` order, creation must precede updates; every `task.updated` must use supported `task.updated.v1` payload structure, with a valid explicit string-array `changedFields` and an object `changes`. A status update must declare `status` in `changedFields` **and** contain `changes.status` with **both raw JSON properties** `from` and `to`, each a nonempty string. A status entry without that declaration, a declaration without the entry, or malformed/unsupported update evidence makes the whole marker false. Every update must also decode successfully as the existing `TaskUpdatedPayload` used by the public history projection; failure anywhere in that payload makes the marker false even if the status pair itself is valid. Updates which unambiguously change only non-status fields need no status pair.
4. Starting from the stored initial status, each status change's `from` must exactly equal the previous stored status; advance to its exact `to`. A discontinuity makes the marker false. Known status-neutral events (`task.comment.created`, `task.checklist.updated`, `task.deleted`) do not invalidate status completeness and do not repair gaps. An unrecognized event type for this task aggregate whose status effect is not understood must conservatively make it false. No-history streams are incomplete, not vacuously complete.
5. Detect raw property presence/types before unmarshalling into Go string fields. The current typed decoder can turn a missing legacy `from` into `""`; this is not persisted evidence. Keep the existing updated-event DTO and projection compatible, but never use such zero values as proof of completeness. No backfill/rewrite of historical payloads is requested. A legacy missing pair anywhere, even outside the returned page, sets `statusHistoryComplete: false` on every page for that unchanged stream.
6. Never infer initial status from current `tasks.status`, an update's `from`, a workflow default, `planned`, a guessed timestamp or actor. Unknown/custom historical keys are returned verbatim. An initial status can legitimately be `done` or a custom key; completeness is about saved evidence, not SkillMad's four supported keys.
7. The marker means **reconstructible status history of the persisted stream at the response's read snapshot**. It cannot certify unlogged external edits, erased evidence or that the client downloaded all pages. Do not claim full historical reality beyond the saved event log. Do not compare with current state to manufacture missing history. Metadata-query failure is an error, not a default true result.

Read page and metadata from one consistent database snapshot (for example, a read-only repeatable-read transaction) so a concurrent append cannot make one response internally contradictory. Keep the public cursor opaque and unchanged: reverse chronological order is `createdAt DESC, id DESC`, next page uses strict tuple `<`. The provider must consume to `nextCursor === null`, concatenate pages in that order and then reverse the **whole sequence**, retaining the ID tie-break. Do not reverse each page independently or sort by timestamp alone.

There is still no cross-request snapshot guarantee. Metadata can change if the stream changes between pages. For a stable import, SkillMad should compare the first event's `(createdAt,id)` with a fresh head read after traversal, and restart/reconcile if it changed; deduplicate by event ID. That detects ordinary concurrent appends, not arbitrary backdated database edits. An unchanged stream yields the same metadata on every page. `statusHistoryComplete: false` means explicitly incomplete; SkillMad may display known evidence but must not present an exhaustive timeline. Missing fields from an older server also mean completeness is unknown and must not be treated as true.

OAS/rolling release: add both fields to `TaskHistoryPage.properties`, nullable string and boolean respectively; do not add them to `required` during compatibility rollout. New implementation always emits both. `initialStatus` is an open status-key string, never a four-key enum. Existing updated-event schema remains `{from: string, to: string}`.

## 5. Workflow and existing task contracts

No workflow or task API change is needed for this request. Before operating on a selected project, SkillMad calls GET `/api/projects/{projectId}/statuses` and explicitly verifies the keys `planned`, `in_progress`, `in_review`, `done` exist. A missing required key or any task/history key SkillMad cannot represent is a visible unsupported-workflow/status error. Never silently map an unknown key to one of those four, rename statuses, replace workflows, or manufacture history to fit them. The Allown API continues to support custom keys.

Keep existing task list/read/create/update contracts and assignment restrictions. Current `CreateTaskInput` has project/title/description/status/priority/assignee/dueAt; despite the older handoff shorthand, it does **not** accept `cycleId` on task creation. No new cycle/tags/criteria field is part of this gap; criteria remain in description if the provider uses them. No delete, comments or checklist integration is requested.

## 6. Exact future file ownership and compatibility

Paths below are relative to `output/workspace-features-20261129/` and identify the canonical sources to carry into a separately authorized implementation checkout. They are **not changed by this document**.

| File | Required future change / review |
| --- | --- |
| `backend/api/internal/auth/session.go` | Explicit safe optional session `tokenContext`, computed capabilities; leave `CurrentUser` JSON and cookie `{user}` unchanged. Put a shared `CanCreateProject(user, workspaceID)` predicate here for session claims and project enforcement: current workspace owner/lead, with an additional unrestricted/write check for PATs. This avoids an auth↔permissions import cycle. |
| `backend/api/internal/projects/handler.go` | Replace unconditional PAT rejection only for create with the specified workspace/unrestricted/write/role predicate; keep cookie CSRF; decode/validate optional `memberIds`. Other project mutations remain as currently authorized. |
| `backend/api/internal/projects/repository.go` | Extend `CreateProjectInput`, preserve `memberIds` during normalization, validate/lock all members before inserts; insert deduplicated membership union atomically in existing create transaction/retry flow. Keep `ProjectDTO` unchanged. |
| `backend/api/internal/workspaces/handler.go` | Compute email eligibility from resolved current auth context and set a package-private context flag for the member query/projection; preserve ordinary list authorization and the existing `ListMembers` interface. The flag is never sourced from query/body input. |
| `backend/api/internal/workspaces/repository.go` | Optional email projection/DTO only when the trusted context flag is set; workspace join remains mandatory. Ordinary member-list callers keep the old response. |
| `backend/api/internal/tasks/history.go` | Add two page fields; inspect raw payload presence/version; whole-stream metadata and continuity computation; consistent page/metadata read snapshot. Preserve event DTO, sanitizer, cursor and pagination behavior. |
| `backend/contracts/openapi.yaml` | Add `Session.tokenContext` and its nested schemas, optional `WorkspaceMember.email`, optional `CreateProjectRequest.memberIds`, and the two page fields. Describe conditional email disclosure, actor ACL, marker provenance and whole-stream semantics. Add Bearer security alternative to project create (cookie+CSRF **or** Bearer), `tasks:write` requirement and unrestricted PAT restriction. Replace “administrator” with `product_owner` / `team_lead`. |
| `web/src/api/auth.ts`, `web/src/api/projects.ts`, `web/src/api/taskHistory.ts` | Compatibility review only by default. Auth consumes `{user}` and ignores extra top-level properties; project parser accepts the unchanged response; history parser ignores added page properties. No frontend feature needs these fields. If later exposed to web, make new fields optional and parse explicitly; do not require them from an older server. |
| `landing/scripts/build-api-contract.mjs`, `landing/scripts/copy-api-contract.mjs` | Use the existing generation path in a later authorized release. It reads sibling backend OAS and task schema, bundles references and records checkout/hash provenance. No generator source change is needed. Generated `landing/api-reference/generated/openapi.json` and published `dist/docs/api/openapi.json` must be regenerated from the final backend contract, not edited by hand. |

No migration is needed: existing token/member/event columns and composite FKs suffice. `backend/contracts/task.schema.json` remains unchanged. `backend/api/internal/tokens/*`, `backend/api/internal/permissions/checker.go`, `backend/api/internal/projectaccess/access.go`, router routes, UI kit, React screens and landing UI source need no behavioral change. Do not change the `PermissionChecker` interface just to expose these capabilities. Keep the existing project-list scope caveat in OAS; the provider's restricted-PAT rejection is not a global security fix.

Optional OAS fields prevent new clients from requiring them during a rolling release. OAS currently uses `additionalProperties: false`; explicitly declare every addition in the relevant schema. New servers are additive for the inspected web runtime parsers, but an external client generated from the old closed schema can reject unknown response properties and needs a schema refresh. Cookie session and cookie roster shapes remain exactly as before, reducing that risk. Existing history event types and `from` string type remain unchanged.

## 7. Risks and handoff acceptance

- **Full-workspace visibility:** lead + unrestricted PAT is insufficient. The first provider mode is owner-only. Root must relay this guard to t98; context scope checks cannot grant or prove lead coverage of every current/future project.
- **Email disclosure:** both scopes on an unrestricted owner/lead PAT now intentionally permit roster email linking. This is a documented additive authority within the existing scopes, not general member access for every read token. Enforce the gate server-side on every request and keep workspace boundaries intact.
- **Scope expansion for create:** existing unrestricted owner/lead `tasks:write` tokens gain project creation. Document that explicitly; restricted tokens and developer tokens must still fail. Token metadata/introspection is informational; endpoint authorization remains authoritative after role/revoke changes.
- **Atomic membership:** validate before defaults/project insertion; concurrent member removal/role change must block or abort safely, and a failed ID must leave no project or grant behind. Granting project access must never elevate workspace role.
- **History honesty/performance:** full-stream checks cost more than one page. Use the existing task-history index and a bounded-memory scan/aggregate; do not cache by task ID alone or inspect only the page. Incomplete legacy events remain incomplete. No data migration or guessed repair is allowed.
- **Pagination/concurrency:** stable tuple cursors are preserved; they are not a frozen cross-page snapshot. The provider needs a stable-head reconciliation pass when importing during writes.

After root separately authorizes implementation/publication, root will functionally check the changes with the **existing harness and its own isolated data**. This design does not create or run tests/fixtures. Acceptance observations: honest owner vs lead context; rejection of team/project-restricted PATs at provider and create; email omitted for read-only/write-only/scoped/developer/cookie callers; cross-workspace isolation; successful atomic member grants and complete rollback on an invalid member; unchanged cookie CSRF and frontend parsing; initial status exported only from real saved creation evidence; a legacy missing pair outside the first page makes every page incomplete; unchanged tuple pagination and unknown-key rejection by SkillMad. No such runtime checks are claimed here.

**Exact proposal for relay:** add safe Bearer-only `tokenContext` to session; conditionally add roster `email` only for current-workspace owner/lead unrestricted PATs with both existing scopes; enable project create for current-workspace owner/lead unrestricted write PATs with optional atomic `memberIds`; add provenance-bound `initialStatus` and whole-stream `statusHistoryComplete` on history pages. Require an owner PAT for SkillMad's all-workspace promise. Preserve lead ACL, cookie frontend contracts, workflow semantics and history cursor/types. Implementation and publication remain a separate task; bulk delete stays separate.
