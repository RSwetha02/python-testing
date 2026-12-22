# ADR-0001: Authentication for the FastAPI pilot

- Status: Proposed — not approved
- Date: 2026-12-22

## Context

The pilot needs registration and login APIs. These endpoints handle passwords
and issue authentication credentials, so their security behavior must be
explicit before implementation.

## Proposed decisions

- Users register and log in using email and password.
- Email verification is disabled for this isolated pilot only.
- Registration returns `201` when successful and `409` for an already-registered
  email. This can reveal account existence; the architect must explicitly accept
  or change this behavior.
- Login returns a generic `401 Invalid email or password` for both an unknown
  email and an incorrect password.
- Successful login returns a JWT bearer access token.
- Registration does not issue a token; the user logs in separately.
- Refresh tokens, logout, password reset and production email verification are
  outside this pilot's scope.

## Decisions required before approval

The architect must resolve and record:

- Password minimum and maximum length and any other password rules.
- Password hashing algorithm and parameters.
- JWT issuer, audience, signing algorithm, token lifetime, key storage and
  rotation procedure. Signing keys must not be committed to the repository.
- Rate-limit owner and limits for registration and login.
- Email normalization and uniqueness rules.
- User identifier format and persistence/migration approach.
- Whether the pilot's no-email-verification and explicit `409` behavior are
  acceptable for its intended environment.

## Consequences

- API errors use the stable codes in `docs/api/error-codes.yaml`.
- Passwords and tokens must never be logged or returned except for the login
  response's access token.
- This proposed decision does not authorize implementation until an authorized
  architect approves it.