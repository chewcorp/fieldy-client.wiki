# Security

The main trust boundaries are the API credential and personal conversation data crossing into a remote HTTP service or local output. `fieldy_client.py` is a thin transport, not an authorization policy or redaction layer.

## Credentials and destinations

`FieldyClient` reads `FIELDY_API_KEY` only when `api_key` is `None`; an explicit constructor value wins. Falsy keys raise `FieldyError`. The client does not load `.env` files, although `.gitignore` excludes `.env`.

`_auth_headers()` constructs bearer authentication and JSON acceptance headers in one seam. The default destination is HTTPS at the Fieldy public v2 API. Python callers can override `base_url`, and requests include the bearer credential. Trust that destination and any injected opener: there is no URL allowlist, HTTPS enforcement for overrides, or client-specific redirect policy. Normal urllib behavior applies.

## Remote effects

The `OPS` catalog includes creation, update, deletion, and share-link operations. `call()` and the CLI do not ask for confirmation or restrict operations to reads. Check operation names, account context, and parameters before invoking writes. Parameter discovery does not enforce schemas or provide a permission boundary. See [Requests](features--requests).

## Personal data

The CLI prints successful response data. HTTP error messages include parsed response bodies, and `FieldyError.body` retains them. `smoke.py` prints user information and summary records. No automatic redaction is implemented; avoid public terminals, shared logs, or pasted diagnostics containing keys or conversations.

`AGENTS.md` requires contributors to read and scrub recorded fixtures before committing them. The custom scan in `scripts/check.py` checks tracked text for issued-key prefixes and suspicious literal assignments; it is not GitHub-native secret scanning or a complete detector of secrets or personal data. Placeholder and length heuristics can miss credentials. Offline tests need no issued key.

## Key source files

| File | Purpose |
| --- | --- |
| `fieldy_client.py` | Auth, destination selection, operations, error/output paths |
| `smoke.py` | Credentialed live checks and personal-data output |
| `scripts/check.py` | Custom key-literal scan |
| `AGENTS.md` | Credential and fixture rules |
| `.gitignore` | Local environment and artifact exclusions |

See [Configuration](reference--configuration), [Data models](reference--data-models), and [Testing](how-to-contribute--testing) for the relevant boundaries.
