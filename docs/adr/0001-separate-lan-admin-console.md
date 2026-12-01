# ADR-0001: Separate LAN-only admin console

## Status

Accepted on 2026-10-18.

## Context

Operators need service-wide counts and a registry of users from the primary Allown database. The end-user application and its API are publicly reachable, while the requested operator interface initially has no application-level authentication.

## Decision

Build the internal admin console as a separate React application and expose its read-only API through a separate backend process. Publish only the console's web port on an explicitly configured LAN bind address. Keep the admin API on the private container network and do not register its routes in the public API router.

The browser never connects directly to PostgreSQL. The admin API provides only aggregate service counts and paginated user registry data.

## Consequences

- The public application cannot accidentally expose admin routes through its existing `/api/` proxy.
- Anyone who can reach the configured LAN address can read user names and email addresses until authentication is added.
- Deployment gains two small services: `admin-api` and `admin-web`.
- A future authentication layer can be added at the admin boundary without changing the public application.
