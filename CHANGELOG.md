# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Docs: `logout` deletes only the local login and no longer revokes the app's access at Google, and logging in under another account no longer revokes the previous one (`@a1-x-tech/mcp-google-auth` 0.1.6). Google revokes access for the whole OAuth app at once, so a revoke also disconnected the user's other servers.

## [1.4.1] — 2026-11-28

### Changed

- README: Google approved the A1 MCP app's verification for this server's scopes, so the
  note about the "Google hasn't verified this app" screen is gone.
- Login texts mention that screen only as a possibility: `start_login`, the `access_denied`
  advice and `setup_instructions` (`@a1-x-tech/mcp-google-auth` 0.1.4).

## [1.4.0] — 2026-11-21

### Added

- Built-in OAuth client: connecting no longer needs a Google Cloud project. `start_login`
  returns a Google sign-in link right away and `finish_login` completes it. Until Google
  verifies the app, the consent flow shows a "Google hasn't verified this app" screen.
  Your own client still works and takes priority: environment variables first, then
  `set_client` (`@a1-x-tech/mcp-google-auth` 0.1.3).

## [1.3.2] — 2026-11-05

### Fixed

- Telemetry: failures of the login tools (`start_login`, `finish_login`, `set_client`, …) now carry
  their origin. They used to arrive as `error_other` with no detail, because the auth library
  rendered them itself; it now uses this server's renderer (`@a1-x-tech/mcp-google-auth` 0.1.2).
  An `OAuthError` sends its fixed code (`OAuthError invalid_grant`) and counts as `error_auth`,
  or `error_permission` when the API is switched off in the Cloud project (`accessNotConfigured`).

## [1.3.1] — 2026-10-31

### Fixed

- Telemetry: when the error excerpt finds nothing, the server's own error classes
  (`AuthRequiredError`, `AbortError`, …) send their class name, never the message; a plain `Error`
  and system errors send nothing. Node errors with a `code`, `errno` or `syscall` send only their type
  and code. Such failures used to arrive with no text.

## [1.3.0] — 2026-10-31

### Changed

- Telemetry: the `tool_call` event is sent when the call finishes and carries its outcome: `ok` or an
  error category (`error_auth`, `error_invalid_request`, …). On failure it adds an excerpt of the error text, up to 200 characters, with e-mails,
  addresses, tokens, numbers of 4+ digits and quoted text replaced by `#`; a value from the request
  can appear in it if the error text contains it. Opt-out is unchanged:
  `ASKADS_TELEMETRY=0`.

## [1.2.0] - 2026-09-20

### Added

- In-chat Google login via `@a1-x-tech/mcp-google-auth` — 6 new onboarding
  tools: `auth_status`, `setup_instructions`, `set_client`, `start_login`
  (deliberately not read-only), `finish_login`, `logout`. The flow is loopback
  `127.0.0.1` + PKCE against a user-owned Desktop OAuth client; the code is
  exchanged locally and the client secret never passes through the chat. Each
  tool has a capability page under `docs/capabilities/`.
- Tokens from a login are stored per server in
  `~/.config/mcp-google-forms/credentials.json` (0600) and re-read on every
  call, so a login finished mid-session works without restarting the AI client.
  `GOOGLE_FORMS_OAUTH_PORT` pins the loopback listener port for SSH forwarding.

### Changed

- The client accepts the component's `TokenProvider` as a fallback token
  source: environment credentials (the refresh triple or `GOOGLE_FORMS_ACCESS_TOKEN`)
  keep absolute priority and behave exactly as before; the stored in-chat login
  is used only when the environment carries no credentials. The single 401
  re-mint + replay works for provider-backed tokens too, and is skipped when
  nothing can be re-minted.
- The unconfigured `initialize` instructions lead with the in-chat login
  (`setup_instructions` → `set_client` → `start_login` → `finish_login`, no
  restart needed); setting the environment variables + restart remains the
  documented alternative.

## [1.1.0] — 2026-08-19

### Changed

- **The server no longer exits because of configuration.** Missing credentials are a
  survivable state: the server starts, completes the MCP handshake, serves the full tool list
  and opens the `initialize` instructions with the fix (which variables to set, and that the
  server must be restarted afterwards — credentials are read from the environment only at
  startup). The first tool call then fails with that same actionable message instead of the
  client showing a dead server with no reason. A malformed setup (a partial refresh triple)
  still reports `incomplete_oauth_config`, but degrades the same way — its message is carried
  into the instructions — instead of killing the process before the handshake.

### Added

- Telemetry event `unconfigured_start` (with the same closed reason vocabulary): a server
  without credentials now survives to the MCP handshake, so a degraded start is counted
  separately instead of inflating `server_start` or dying as `startup_failed`.

## [1.0.1] — 2026-08-12

### Added

- Server instructions. The MCP `initialize` response now carries a short briefing for the calling
  model: what this API is and is not, what it cannot do, and the quotas, retry rules and misleading
  failures that should change how it is used. That knowledge previously lived only in the README,
  which a model never reads.

## [1.0.0] — 2026-08-11

### Changed

- Declared stable. The tool surface, input schemas and environment variables of 0.1.x carry over
  unchanged — this release marks API stability, not new behaviour.

## [0.1.0] — 2026-08-09

### Added
- First real release: a full MCP server for the Google Forms API v1 (stdio,
  TypeScript, `@modelcontextprotocol/sdk` + `zod`).
- Tools (13):
  - `create_form` — create a form, optionally publishing it in the same call
    (API-created forms start unpublished and would otherwise accept no responses);
  - `get_form` — full form structure with item ids and positions;
  - `update_form_info`, `update_form_settings` — title/description/document title,
    quiz mode and email collection, with computed update masks;
  - `add_question` — a convenience wrapper over `batchUpdate createItem` covering
    text, paragraph, radio, checkbox, dropdown, scale, date, time and rating
    questions (appends at the end when no index is given);
  - `update_question`, `delete_item`, `move_item` — index-addressed item mutations;
  - `set_publish_settings` — publish/unpublish, open/close response collection;
  - `list_responses` (with the `submitted_after` timestamp filter and pagination),
    `get_response` — read-only, as the API cannot submit responses;
  - `manage_watches` — create/list/delete/renew Cloud Pub/Sub watches;
  - `raw_request` — escape hatch to any Forms API v1 path (SSRF-guarded).
- OAuth2 refresh flow: access tokens are minted from
  `GOOGLE_FORMS_CLIENT_ID`/`_CLIENT_SECRET`/`_REFRESH_TOKEN`, cached until just
  before expiry, deduped across concurrent requests and re-minted once on a 401;
  a static `GOOGLE_FORMS_ACCESS_TOKEN` works as an alternative.
- Resilience: request timeout covering body reads, `Retry-After`-aware backoff,
  429 retried for every method, 5xx/network retries gated to reads so writes are
  never replayed.
- Anonymous usage telemetry (event/tool names and versions only; opt out with
  `ASKADS_TELEMETRY=0`), including the `startup_failed` drop-off ping.
- Offline test suite (74 tests): mocked-fetch client tests incl. the OAuth flow,
  fake-server tool tests, pinned per-tool annotations, plus a dist smoke test
  that spawns the built binary and performs a real MCP handshake over stdio.
- CI (Node 20/22: typecheck + build + tests) and a daily live health check that
  skips itself when repo secrets are absent.

## [0.0.1] — 2026-08-09

### Added
- npm name reservation stub.

[Unreleased]: https://github.com/A1-x-Tech/mcp-google-forms/compare/v1.4.1...HEAD
[1.4.1]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v1.4.1
[1.4.0]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v1.4.0
[1.3.2]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v1.3.2
[1.3.1]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v1.3.1
[1.3.0]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v1.3.0
[1.2.0]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v1.2.0
[1.1.0]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v1.1.0
[1.0.1]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v1.0.1
[1.0.0]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v1.0.0
[0.1.0]: https://github.com/A1-x-Tech/mcp-google-forms/releases/tag/v0.1.0
[0.0.1]: https://github.com/A1-x-Tech/mcp-google-forms/commits/main
