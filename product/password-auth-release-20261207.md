# Password login release — 2026-12-07

Published on `https://allown.ru/app/`; LAN administration: `http://172.16.0.61:18084/` → **Авторизация** → **Вход по логину и паролю**. Final setting: **off**. Enabling displays the fields, disabling removes and clears them within 5 seconds (also refreshed on focus) and immediately blocks new password sessions server-side. Existing sessions continue to work.

The operator creates only new accounts directly in PostgreSQL. There are no registration or account/credential creation forms. Replace all examples in `backend/infra/deploy/create-password-user.sql` before executing it. Passwords are stored as bcrypt hashes through pgcrypto; account creation alone grants no workspace membership. The user completes regular onboarding after the first login.

## Released source

| Repository | Version | Commit |
| --- | --- | --- |
| backend | 0.8.10 | `527a3cf05f966471a1377f3ce0e72f361c71f715` |
| web | 0.5.9 | `b308cd6178be9202c28844eb6c760bf6b44d19f1` |
| admin | 0.1.1 | `a5ec5831a1f1321a3e25eeec03316d47c5641416` |
| UI kit (unchanged) | 0.1.3 | `639bacefd468acd16641007df834e44a414f24c2` |
| documentation in assembly | — | `82cd2f11caf709dd8d326e49b3695991d5095de4` |

All changes are committed locally on `feature/password-auth-20261207`. No push or merge was performed. Existing workspace branches and unfinished changes were preserved. Source checkouts are attached to the chat under `/Users/serk/.codex/worktrees/password-auth-20261207/`.

## Verification

- Web: all 129 tests passed with `NODE_OPTIONS=--no-experimental-webstorage npm test`; Node 26's experimental global localStorage conflicts with the existing jsdom setup without this flag. TypeScript and production build passed.
- Admin: all 8 tests, TypeScript and production build passed.
- Backend: `go vet ./...`, production Linux builds, and full `auth`/`admin` packages against a separate PostgreSQL database passed. The test database preinstalled pgcrypto in public to avoid existing parallel test-schema cleanup removing that extension.
- Complete backend suite still has four pre-existing failures, reproduced against the unchanged deployed baseline `ab1c8b8`: `TestRouterMountsTokenCreateRoute`, `TestHandlerCreatesToken`, `TestHandlerRejectsDeveloperTokenCreation`, and `TestHandlerRevokesToken` (401 instead of their expected statuses). These were not altered by this task.
- Independent source review found and verified the proxy fix: nginx must preserve `$http_host`, and Vite `/api` proxies must retain the browser Host. This keeps Origin comparisons working with port 18084.
- Published API: two temporary SQL accounts; incorrect, first and repeated logins; Secure/HttpOnly cookie/session behavior; new users have no foreign workspaces; a second user cannot switch to the first user's workspace; no registration endpoint; admin settings unavailable on the public router; cross-origin updates rejected; disabled login rejected.
- Published browser: successful login using Tab/Enter; correct first-login onboarding; switch works with Space; filled fields disappear without page reload after disabling; no console errors on the tested path. Tested at the actual browser viewport, including the narrow admin panel.
- All 8 published app/admin files matched release payload hashes. API/app/admin health checks passed. Original data counts remained unchanged after cleanup. The two test accounts, their sessions, their workspace and the separate test PostgreSQL container were removed. Final setting is false; no password accounts were left in production.

## Deployment and recovery

Release directory: `/srv/task-tracker/releases/password-auth-20261207`. The release assembled pinned source archives, existing image bases, new Go binaries and production frontend builds. Only API, app-web, admin-api and admin-web were replaced. Other services kept their image/container identity and start time. Free disk after release: about 12.5 GiB; inode availability was checked.

Migration `0026` is additive. The previous 25 migration checksums were preserved. A custom PostgreSQL dump was restored into the separate test PostgreSQL container before DDL and its table counts/migration checksums matched the working database. Backup: `before-password-auth.dump` in the release directory; checksum/restore evidence: `backup-proof.json`. The actual dump remains only on the server; safe checksum/count evidence was copied locally without database contents.

The original four containers remain stopped under their original names with suffix `-before-password-auth-20261207`; their images and bind sources are retained. For runtime recovery, remove or rename only the four replacements, restore the original names, then start original API before app-web and original admin-api before admin-web. Keep additive migration 0026; do not restore a database dump over newer user data. The deployment script contains automatic rollback with the same dependency ordering and journals targets before stopping them; a mocked rename failure verified that it restarts the original target without deleting it.

Safe local evidence: `output/password-auth-20261207/deployment-proof.json`, `final-verification.json`, `published-api-qa.json`, and `backup-proof.json`. The private runtime baseline and actual database backup remain only on the server.
