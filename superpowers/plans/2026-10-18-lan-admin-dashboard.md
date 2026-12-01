# LAN Admin Dashboard Implementation Plan

**Goal:** Deliver a separate LAN-only read-only console for service totals and registered users.

**Architecture:** A dedicated Go admin API reads the primary PostgreSQL database and is reachable only from the admin nginx container. A standalone React/Vite app consumes two relative API endpoints and uses the shared UI kit. Docker Compose publishes only the admin web port on a configurable private address.

**Tech Stack:** Go 1.23, PostgreSQL 16, React 18, TypeScript, Vite, Vitest, nginx, Docker Compose, `@task-tracker/ui`.

**Spec:** `superpowers/specs/2026-10-18-lan-admin-dashboard-design.md`

## Global Constraints

- Read-only behavior only.
- No route may be added to the public API router or public web nginx.
- The default host bind remains `127.0.0.1`; LAN exposure requires an explicit private address.
- UI controls come from `@task-tracker/ui` and render inside `.tt-theme`.

## Tasks

### 1. Service summary vertical slice

- Write failing backend HTTP and repository tests for global counts and soft-deleted task exclusion.
- Implement the admin repository, handler, router, and dedicated command.
- Write a failing frontend test for the four metric cards and implement the dashboard view.
- Run focused and full backend/frontend checks.

### 2. Registered users vertical slice

- Write failing backend tests for search, stable newest-first ordering, workspace counts, and pagination.
- Implement the paginated users endpoint.
- Write failing frontend tests for results, search, paging, empty, and error states.
- Implement the user registry view using shared UI-kit controls.
- Run focused and full backend/frontend checks.

### 3. LAN packaging and verification

- Add Docker/nginx packaging for the admin app.
- Add private `admin-api` and configurable `admin-web` services to Compose.
- Document local and LAN startup with the explicit privacy warning.
- Build both binaries/apps and validate that the public routers contain no admin endpoints.
