# SkillMad Integration Implementation Plan

**Goal:** Implement the accepted additive integration contract independently of bulk delete.

**Architecture:** Backend remains authoritative for current workspace authorization and project membership. History metadata scans the persisted stream within the page's repeatable-read snapshot. Web and landing are reviewed only; no generated output is changed.

**Tech Stack:** Go, PostgreSQL, OpenAPI, TypeScript.

**Spec:** `superpowers/specs/2026-11-29-skillmad-integration-design.md` (accepted contract; historical wording about future authorization is superseded by the implementation request).

## Global Constraints

No new tests, fixtures, migrations, generated files, servers, deployment, commits or agents. Work from the specified published SHAs; preserve existing interfaces and cookie behavior. Use offline Go toolchain and caches. Release remains separate from bulk delete.

## Review Focus

- Resolve current workspace and role for each permission; restricted PATs cannot create or disclose emails.
- Validate and lock all project members before default or project insertion; rollback on any failure.
- Reject null and malformed memberIds without leaking identity; retain existing response shape and CSRF policy.
- Scan every persisted task event in order, preserving raw status evidence and conservative completeness.
- Keep page and metadata in one snapshot and preserve cursor and client parsing compatibility.

## Tasks

- [x] Implement Bearer session capabilities and conditional workspace member email.
- [x] Implement atomic project creation and member grants.
- [x] Implement bounded-memory whole-stream history metadata in one read snapshot.
- [x] Update OpenAPI and changelog; review existing web parsers and landing generator without changes.
- [x] Run offline Go build/vet and suitable existing checks without introducing fixtures; review final diff and publish path/hash report for root verification.

## Verification and handoff

- Offline Go 1.23.12: API and worker build and vet passed. All API test packages compiled with `go test ./... -run '^$'`; selected existing auth/project/member/history unit tests passed. No new tests or fixtures were made.
- Web runtime parsers ignore the additive session/history properties and project creation retains its existing DTO. Landing generation was inspected but not run: it must use the final backend SHA.
- Root will run functional verification against the existing isolated data and handle any later carry, review and release. This plan does not claim runtime or deployment verification.
- Self-review only: no independent reviewer was dispatched because the user prohibited agents. No commit or publication was performed.
