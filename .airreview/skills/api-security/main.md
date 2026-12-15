---
name: api-security
description: authorization and input validation on API routes
applyTo: "apps/api/src/**"
---
# API security

Each API module is controller, service, repository, with dto and validation files. The
`customers` module is the reference.

## Rules

- Every route is protected by `requireRole(...)` from `apps/api/src/middleware/auth.middleware.ts`,
  including routes that only read. A route without it is open to anyone.
- Every handler that reads a body or query parses it with the module's `*.validation.ts` in the
  controller, before calling the service. A body cast with `as SomeDto` is not validation.
- Authorization lives in middleware, never only inside a handler.
- Services never trust their caller: they receive validated values.

## How to check a change

List the routes the change adds or edits. For each one, compare with its siblings in the same
controller: if the others have `requireRole` and a validation call and this one does not, that
is the finding. Quote both lines.

Severity: missing `requireRole` BLOCKER. Missing validation on a route that writes CRITICAL.
Missing validation on an internal read-only route MINOR.
