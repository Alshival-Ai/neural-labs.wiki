# ADR 0052: Optional Codex sign-in sharing with private Terminal

Status: Implemented in source; existing deployments require an operator upgrade.
Date: 2026-10-18

## Decision

The personal OpenAI card in Settings → Model Provider offers **Keep sign-ins
separate** (the default) and **Use the same Codex sign-in**. Consent belongs to
the personal connection owner; administrators cannot opt in another person or a
shared, Team, background, Claude, or API-key account. Migration 31 adds the
false-by-default `native_connections.terminal_auth` preference and database
constraints. Existing credentials, generations, saved defaults, jobs, and history
are preserved.

For an opted-in personal Codex connection, the control plane issues a session-
bound `terminal.open` lease when opening a private terminal. Bubblewrap mounts
that connection's `.codex` directory over `.codex` in the owner's interactive
home. Both Neura and the CLI use the same files, including atomic replacements
and token refreshes. The rest of the terminal home remains unchanged. The
runtime does not copy tokens, create authentication symlinks, or mount an account
parent directory. This shares Codex configuration/session state in that directory
as well as authentication; it never connects the underlying server's staff login.

Separate mode uses the preserved interactive home and its independent Codex
login. Disabling sharing changes no credential files and invalidates shared
terminal lease renewal; affected shells close at their next authorization check.
New private terminals use the chosen mode. Existing separate terminals retain
their current environment until reopened. Disabling sharing does not invalidate
chat credentials, defaults, or scheduled policies.

Team terminals use a separate interactive home and never automatically receive
personal provider credentials. Shared-workspace AI credentials cannot be attached
to Codex terminals. Authentication, maintenance gates, same-origin/CSRF controls,
owner checks, credential generation checks and periodic membership renewal remain
in effect. Editors and other providers retain their existing selection rules.

## Validation

Focused tests cover owner-only preference updates, CSRF and stale generations,
opt-in/default/opt-out behavior, preserved independent credentials, Team and
cross-owner rejection, lease revocation, UI persistence and save failure. The
operator smoke probe uses generated credentials to verify bidirectional directory
updates, atomic replacement, sign-out, separation, and provider protocol
initialization without sign-in or inference on native amd64 and arm64.
