# Requests
Active contributors: Russell (project guidance; client implementation commits are agent-attributed).

## Purpose

`FieldyClient.call(op_name, **params)` is the shared request path for cataloged operations. Convenience methods and the CLI delegate to it; there is no separate transport module or response-model layer.

## Request flow

1. Resolve the operation in `OPS`. An unknown operation raises `FieldyError` before any network I/O.
2. `_fill_path()` copies parameters, requires each `{placeholder}`, converts its value to a string, URL-quotes it with `safe=""`, and removes it from the remaining parameters. Missing placeholders also fail before I/O.
3. Append the filled path to the configured base URL. `_auth_headers()` supplies `Authorization: Bearer …` and `Accept: application/json`.
4. Encode remaining GET/HEAD parameters with `urlencode(..., doseq=True)`. For other methods, nonempty remaining parameters become UTF-8 JSON with `Content-Type: application/json`; an empty remainder sends no body.
5. `_request()` constructs a `urllib.request.Request` and calls the configured opener with a 30-second timeout.

The constructor accepts `api_key`, `base_url`, `urlopen`, and `sleep`. These are configuration and test seams, not a plugin framework; see [Configuration](reference--configuration). Authentication headers are centralized in `_auth_headers()`.

## Responses and errors

`_parse_body()` returns `{}` for an empty body. Otherwise it decodes UTF-8 with replacement and returns parsed JSON, falling back to text when JSON decoding fails. Results are not restricted to dictionaries or checked against an API schema.

HTTP errors become `FieldyError` with the HTTP status and parsed body attached as `.status` and `.body`. `URLError` and `TimeoutError` are wrapped without HTTP status/body. This is not a blanket exception wrapper: serialization failures and unrelated exceptions are not normalized.

There is exactly one retry after an HTTP 429. `Retry-After` accepts integer seconds or an HTTP-date; negative or past delays clamp to zero, and missing/invalid values yield zero. After sleeping, the same request is attempted again. A second 429 raises normally; other HTTP failures and timeouts are not retried. The wait has no explicit maximum, and 30 seconds is the opener timeout per attempt, not an overall deadline including sleep.

## Caller responsibilities and modification points

CLI `call OP --name value` and `--name=value` flags remain strings, including values that resemble numbers, booleans, or JSON. There is no schema coercion, pagination iterator, or rich validation. Python callers can supply structured values directly. Catalog parameter names do not form an allowlist.

Write operations execute without confirmation, dry-run mode, or read-only safety gates. Choose operations and destinations deliberately; see [Security](security). Change request assembly in `call()`, I/O/error handling in `_request()`, and authentication only in `_auth_headers()`. [Debugging](how-to-contribute--debugging) covers failure investigation.

## Key source files

| Repository file | Responsibility |
| --- | --- |
| `/home/rgh/git/gh/chewcorp/fieldy-client/fieldy_client.py` | Request construction, parsing, errors, retry, and CLI. |
| `/home/rgh/git/gh/chewcorp/fieldy-client/tests/test_client.py` | Stubbed assertions for auth, query/body, errors, retry, and unknown operations. |
