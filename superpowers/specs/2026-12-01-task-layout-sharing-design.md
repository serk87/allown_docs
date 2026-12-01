# Task layout and sharing

Requested: compact task properties before the description, checklists below it, and sharing a direct task link that respects existing permissions.

Use the existing task dialog and UI kit controls. Put the seven properties in one compact panel between the title and description; keep the checklist below the description. Every row uses the same icon, label and value columns on all screen sizes. Group status/priority, owner/assignee and project/cycle/due date with subtle separators. Use matching avatars for owner and assignee, and remove the redundant task key above the title. Keep the existing inline editing and activity panel.

Place project context, task key, Share, task actions and close in the dialog's main header, removing the separate context row below it. On narrow screens the header uses two compact rows. Extend the exported UI kit Dialog with generic `headerContent` and `headerActions` slots; keep `title` as the accessible dialog name and preserve built-in close and focus behavior.

Build on the published task-tag release (web 074d444, UI kit 3d8f849; backend contract ab1c8b8). Preserve workspace tag management, task creation/assignment/removal, task-list and card display, filtering, history and realtime catalog updates. Reuse TaskTagEditor in a compact block before the description. Closing tag management must leave the task open; a current-task read denial invalidates a pending tag save and hides the task and sharing controls.

Share via a dialog containing a selectable link and a copy action. Use `/app/tasks/{taskId}?workspace={workspaceId}`: the immutable task ID survives project moves and renames. Explain that sharing preserves existing access. Clipboard failure leaves the link available for manual copying.

On a direct link, wait for the authenticated workspace list. Switch only to a workspace in that list, keep the requested URL through login and switching, then load the task through the existing ACL-filtered API. Missing membership and task 403/404 show a generic unavailable state without task data. A failed switch supports an explicit retry and must not loop.

Implementation choice: reuse the existing workspace switch and task read endpoints. No new public-access token, backend schema, or access grant is needed. A task-only URL without a workspace remains supported in the current workspace.

Validation: share/copy including unavailable clipboard; same and different accessible workspaces; missing workspace membership and inaccessible projects; login return path; full web tests and production build; desktop/mobile browser layout and keyboard checks.
