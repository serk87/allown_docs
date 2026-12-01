# Task layout and sharing implementation plan

> Execute inline with superpowers:executing-plans; use behavioral tests for navigation and sharing.

**Goal:** Compact properties above the description, checklists below it, and permission-aware share links.
**Architecture:** Existing React task dialog, UI kit Dialog/TextField/Button, current workspace-switch API and task ACL.
**Spec:** ../specs/2026-12-01-task-layout-sharing-design.md

## Constraints

- Preserve unrelated prototype work. Current integration base is the published task-tag release: web 074d444, UI kit 3d8f849 and docs eaa9fb6, using the existing backend tag contract ab1c8b8.
- All changed controls use @task-tracker/ui; no new dependencies or backend contract.
- Keep both Russian and English strings, application base path, immutable task IDs and existing ACL.

## Review focus

- No task read before the requested workspace is authorized and active.
- Failed workspace switch must not loop or leak old task data.
- Query-only navigation and browser history must re-evaluate workspace context.
- Login must preserve the task URL and workspace query.
- Clipboard denied/unavailable must leave a selectable URL.

## Tasks

- [x] Add failing App regressions for workspace-aware links, denied access, login return and sharing/copy fallback; run them.
- [x] Add TaskShareDialog with a permanent workspace-aware URL and localized strings. Pass current workspace identity to task dialogs opened from all/my tasks.
- [x] Gate direct task rendering on workspace membership/switch completion; preserve URL, support retry, and clear task details on 403/404.
- [x] Reorder task content and apply a compact properties panel with aligned rows and semantic groups. Preserve existing controls and editing callbacks.
- [x] Run relevant and full web tests, TypeScript and production build. Check desktop/mobile UI, focus and keyboard behavior. Review complete diff and record actual results.

## Progress

Ruling: native worktree creation did not return; created project-local Git worktrees instead. Source web prototype and unfinished task-tag changes are untouched.
Ruling: use system Node 26 with `NODE_OPTIONS=--no-webstorage` for Vitest. Homebrew Node 24 has a missing dylib; bundled Node 24 cannot load the local native Rollup module due to its code-signing constraints. No dependency changes were needed.

## Verification results — local implementation, unpublished

- `NODE_OPTIONS=--no-webstorage node node_modules/vitest/vitest.mjs run`: 12 files, 112 tests passed. Baseline had two stale assertions (Integrations was expected disabled although shipped, and one exact socket count predated catalog/checklist subscriptions); aligned those assertions with current product behavior.
- `node node_modules/typescript/bin/tsc -b`: passed.
- `node node_modules/vite/bin/vite.js build`: passed.
- Local Chromium with synthetic API fixtures: 1440, 1024, 768, 390 and 320 px; property/description/checklist order, dialog bounds, picker Escape, selected share URL, copy and focus return passed. The underlying application shell has an existing horizontal overflow at 320 px; the task and sharing dialogs themselves fit the viewport.
- Independent read-only code review found partial-switch session reconciliation, target-specific switch errors, repeated mismatched-session attempts and move-preview access revocation issues. Each was reproduced, fixed and covered. A pending-switch/unmount regression was also reproduced and fixed. Native browser QA found nested share Escape closing the parent task; the sharing dialog is now a sibling, preserving focus and the task.
- Existing backend GET task handler, workspace membership and project-access SQL were inspected. No backend code or contract changed. Go tests were unavailable locally (`go` is not installed); live OAuth providers and production permissions were not exercised.
- No commits, push, merge or deployment performed. Source prototype and unfinished task-tag work remain untouched.

## Layout refinement after user feedback

- Replaced the alternating field positions with one panel: fixed label/value columns, status/priority, owner/assignee and project/cycle/due groups; matching participant avatars and no duplicate key above the title.
- Added browser geometry assertions that every label and value starts in the same column. The previous layout failed this check; the revised layout passes at 1440, 1024, 768, 390 and 320 px. Existing picker, share, clipboard and focus checks also pass.
- Fresh verification: 112/112 web tests, TypeScript and production build passed. No backend or UI kit implementation changes were needed.

## Header refinement

- Moved project context, task key, Share and the actions menu into the main dialog header before close. Removed the separate context row; desktop uses one row and narrow screens use two compact rows.
- Extended UI kit Dialog with `headerContent` and `headerActions`, retaining `title` as its accessible name. Added a regression for header actions and focus, a dedicated Overlays/Dialog story and a shared Overview/Docs example; updated the package catalog and changelog.
- UI kit changes now live in this task's own UI kit worktree and are consumed by the adjacent web checkout. The original project-cycles UI kit is unchanged.
- Fresh checks: UI kit typecheck, 17/17 tests, package build and Storybook build passed; web TypeScript, 112/112 tests and production build passed. App browser checks pass at 1440, 1024, 768, 390 and 320 px, including header bounds, controls in the main header, absence of the old row and preserved sharing/focus.
- The dedicated Dialog story passes at 1100, 390 and 320 px: open/close, Tab, header actions/menu, Escape, focus return and viewport bounds. Docs and Overview use the same example and passed a browser interaction check too.
- No backend changes, commits, push, merge or deployment.

## Integration with the published task-tag release

- Fast-forwarded the isolated web, UI kit and docs branch bases to the published tag release and restored this task's local changes. Conflict resolution preserved the tag read/mutation sequence guards and workspace provider as well as the new access-generation guard, header and sharing. No existing release branch was changed; recovery stashes and patch backups remain available.
- Kept TaskTagEditor before the description with a compact selector/actions layout. Existing tag creation, renaming, confirmed deletion, assignments, task lists/cards, filters, history and realtime behavior remain in the base.
- Added an App regression editing tags through a direct task link and opening Share from the header.
- Independent integration review identified an access-denial GET ignored during a pending tag PATCH. Reproduced it with a failing delayed-save test, then allowed current GET 403/404 to invalidate the save; successful stale reads remain guarded.
- Browser QA reproduced Escape in the portaled tag-manager dialog closing the parent task. Fixed cancellation propagation in exported UI kit Dialog and added a failing-then-passing regression and a dedicated PortaledChild story.
- Final verification: web 126/126 tests, UI kit 24/24 tests, both typechecks and production builds, and Storybook build passed. App browser cases at 1440/1024/768/390/320 px cover visible/selected tags, persisted assignment requests, manager open/close, picker Escape, main-header placement and sharing. The existing 320 px underlying shell overflow remains outside this card change; dialogs fit.
- Backend implementation and migrations were not changed or redeployed. This combined frontend/UI kit implementation remains local and unpublished.

## Published release — supersedes the earlier unpublished stage notes

User approved publication. Web 0.5.7 (`27ea916`) and UI kit 0.1.2 (`d31d981`) were committed locally, assembled from clean archives and published as `task-layout-sharing-20261201-r1` on allown.ru/app/. Only app-web changed; API and all 25 migration checksums remained unchanged, as did all 12 non-target containers. Published verification passed 43 checks with no page errors, including two-account access control, workspace selection, sharing, tags and mobile layout. Both smoke fixtures were removed, sessions revoked and server-side credentials deleted. Real OAuth providers and WebSocket were not exercised in the published smoke. No push or merge was performed. Exact versions, artifacts, scope, limitations and recovery are recorded in [the release report](../../product/task-layout-sharing-release-2026-12-01.md).

## Final adjustments requested before GitHub publication

- Keep the header menu within its native Dialog; reproduce the clipping before fixing the shared Popover, add a separate DropdownMenu header story and verify Docs/Overview.
- Move bulk deletion to the far right after routine actions, retaining confirmation and matching keyboard order.
- Local verification passed 126 web and 25 UI kit tests, types/builds/Storybook, five app widths and six story cases. Preserve the existing 320 px shell limitation.
- Publish the exact checked feature commits and a unique r2 tag through GitHub, then verify only the required web runtime and temporary QA cleanup. Current release status is maintained in [the r2 report](../../product/task-layout-sharing-github-release-2026-12-01.md).

## Verified r2 publication

Web 0.5.8 / UI kit 0.1.3 were committed and pushed in the task feature branches. Published r2 passed 52 checks with no page errors, including visible header menu bounds, separated bulk deletion, no deletion request after cancellation and a surviving task GET. Only app-web changed; all 12 non-target containers and all 25 migration checksums remained unchanged. Synthetic data, sessions and credentials were removed. GitHub r2 releases use a unique tag, with open linked PRs and no merge. Web PR targets the actual default/base import/current-workspace because dev diverged before the published source lineage. Exact records and limitations are in the r2 report.

## Merge and API documentation follow-up — 2026-12-02

All three original PRs are merged into their actual primary branches with release-identical trees; 151 tests passed again. User selected OpenAPI/reference documentation only. Contract 0.9.1 documents 90 existing operations, tags and UUID/workspace links; payload schema and Go runtime remain unchanged. Documentation/landing contract commits and guide were accepted through linked PRs. Public reference passed 50 checks at 1440/390/320, with no writes/page errors. Only landing-web changed; all 12 non-target containers, 25 migration checksums, nginx and 48 non-API static files remained unchanged. Exact hashes, merges, limits and recovery are in product/2026-12-02-task-layout-sharing-merge-api.md.
