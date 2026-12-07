# Authentication

The MVP supports two authentication modes:

- Development session for preview and internal testing, enabled only with `ENABLE_DEV_SESSION=true`.
- Yandex ID OAuth for browser login.

## Yandex ID OAuth

Backend routes:

- `GET /auth/yandex/start`
- `GET /auth/yandex/callback`
- `GET /api/auth/session`

Required environment variables:

- `YANDEX_OAUTH_CLIENT_ID`
- `YANDEX_OAUTH_CLIENT_SECRET`
- `YANDEX_OAUTH_REDIRECT_URL`
- `AUTH_SESSION_SECRET` with at least 32 bytes of random material

The start route redirects to Yandex OAuth with `response_type=code`, the configured client id, redirect URI, requested scopes, and a signed state value. The callback route validates the signed state and state cookie, exchanges the code for an OAuth token, loads the Yandex profile through `login.yandex.ru/info`, links the Yandex subject to a local user, and issues cookies.

## Session Cookies

`plane_session` is an opaque HTTP-only session cookie. Only the hash is stored in PostgreSQL.

`plane_csrf` is a non-HTTP-only CSRF cookie. Cookie-authenticated mutation routes must send the same value in `X-CSRF-Token`, and the backend also verifies the token against the hashed CSRF value stored on the active session row.

New users have no workspace membership. Regular onboarding creates their workspace. Existing users are linked by email first, preserving their current workspace roles. A default workspace setting never grants access.

## Operator-provisioned password accounts

The LAN console at `http://172.16.0.61:18084/` has an **Авторизация** section and a **Вход по логину и паролю** switch. The setting is persisted in `auth_settings`, defaults to false and applies without a restart. Public `GET /api/auth/methods` returns `passwordEnabled`; the login page refreshes it every 5 seconds and on focus. Disabled/unavailable settings remove the fields and clear entered credentials. `POST /api/auth/password` checks the same setting before issuing a session. Disabling blocks new password sessions; existing sessions remain active.

The user explicitly chose **new accounts created directly in PostgreSQL**. There is no public/admin registration, account creation or credential assignment form. Use the reviewed SQL template `backend/infra/deploy/create-password-user.sql`, replacing the example email, display name, initials, login and password. It inserts a new user and `user_password_credentials` atomically; an existing email/login makes the transaction fail. `crypt(password, gen_salt('bf', 10))` uses the already-installed pgcrypto extension. Store only this bcrypt hash. The template checks at least 12 characters and at most 72 UTF-8 bytes; logins have 3–120 characters, no whitespace/control characters, and case-insensitive uniqueness.

Account insertion grants no workspace membership or access to other users' data. Password sessions use the existing Secure/HttpOnly session cookie, CSRF token and membership verification. Ten failed attempts lock credentials for 15 minutes. To unlock an account manually after identifying it, set `failed_attempts = 0, locked_until = NULL` for its credentials row.

The LAN admin API exposes only `GET/PUT /api/auth/settings` for this change and stays separate from the public router. Mutations require same-origin JSON; preserve the Host header including `:18084` through proxies. Login and password fields are masked from session analytics and are not logged.

## Preview Notes

Real Yandex OAuth requires an app registered in Yandex OAuth with the preview callback URL. Without real client credentials, the backend can still verify route wiring and redirects, but the full external callback cannot complete against Yandex.
