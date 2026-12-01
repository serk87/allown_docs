# LAN Admin Dashboard Design

## Problem Statement

An Allown operator cannot see how many users, workspaces, projects, and active tasks exist across the service or inspect the registry of signed-up users without querying the primary database manually.

## Solution

Provide a separate, read-only internal admin console backed by the primary Allown database. The console is reachable from the local network on a dedicated port and is not routed through the public application. Its first release intentionally has no login.

## User Stories

1. As an operator, I want to see total registered users, so that I can understand adoption.
2. As an operator, I want to see total workspaces, projects, and active tasks, so that I can understand service usage.
3. As an operator, I want to browse registered users with their email, registration date, and workspace count, so that I can inspect sign-ups.
4. As an operator, I want to search users by name or email, so that I can find a person quickly.
5. As an operator, I want paginated results, so that the console remains usable as the registry grows.
6. As an operator, I want explicit loading, empty, and error states, so that I can distinguish slow data from missing or failed data.
7. As an operator, I want the console to be reachable from another machine on the LAN, so that it is not tied to the application host.

## Implementation Decisions

- Add a separate backend command with a dedicated router and read-only repository. It reuses the primary database connection settings but does not reuse the public API router.
- Expose `GET /api/summary` for counts and `GET /api/users?page=<n>&q=<text>` for a fixed-size page of users.
- Count non-soft-deleted tasks. Count all current user, workspace, and project records.
- Search user display names and emails case-insensitively. Sort users newest first with ID as a stable tie-breaker.
- Build a standalone React/Vite application in `admin/` using `@task-tracker/ui` and its stylesheet inside `.tt-theme`.
- Build and serve the console with nginx. Proxy its `/api/` path only to the private `admin-api` container.
- Add `admin-api` and `admin-web` to the production compose file. Publish only `admin-web` using explicit `ADMIN_WEB_BIND_ADDR` and `ADMIN_WEB_PORT` values.
- Do not add admin routes to the public nginx or public API.
- Do not add authentication, mutations, exports, user suspension, or content inspection in this release.

## Testing Decisions

- Backend handler tests exercise methods, parameter normalization, success envelopes, and repository failures through the HTTP seam.
- Repository integration tests exercise aggregate counts, soft-deleted task exclusion, search, ordering, workspace counts, and pagination against PostgreSQL when the integration database is available.
- Frontend tests exercise visible dashboard values, user search, pagination, empty state, and request failures using the browser-facing fetch seam.
- Production builds and container configuration are verified separately from unit tests.

## Out of Scope

- Authentication and authorization.
- Public internet access.
- Editing or deleting users and their data.
- Viewing workspace, project, or task content.
- Historical charts and analytics events.

## Further Notes

Because names and email addresses are personal data, the LAN bind address is a security boundary. The default deployment value must remain loopback unless an operator explicitly sets the server's private address.
