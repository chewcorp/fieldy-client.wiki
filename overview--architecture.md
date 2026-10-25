# Architecture

The runtime is a single synchronous Python module. Both Python callers and the CLI enter the same `FieldyClient` methods in `fieldy_client.py`; external traffic goes directly to Fieldy's hosted HTTP API.

## Components

```mermaid
graph LR
    Python["Python caller"] -->|methods and dictionaries| Client["FieldyClient"]
    CLI["CLI main"] -->|parsed string flags| Client
    Catalog["Static OPS catalog"] -->|method and path| Client
    Env["FIELDY_API_KEY"] -->|bearer credential| Client
    Client -->|Request with 30-second timeout| HTTP["urllib.request"]
    HTTP -->|HTTPS| Fieldy["Fieldy public API v2"]
    Fieldy -->|JSON or HTTP error| HTTP
    HTTP -->|parsed body or FieldyError| Client
    Spec["Published API reference"] -->|maintainer refresh| Generator["tools/refresh_ops.py"]
    Generator -->|rewrites marked block| Catalog
```

The generator runs only when a maintainer invokes `tools/refresh_ops.py`. Runtime discovery never fetches the specification.

## Request path

In `fieldy_client.py`, `FieldyClient.call()` looks up an operation, fills and URL-encodes path parameters, and passes remaining values as query parameters for GET/HEAD or JSON for other methods. `_auth_headers()` supplies the bearer and Accept headers. `_request()` parses response bytes and normalizes HTTP, URL, and timeout failures into `FieldyError`.

A 429 response permits one retry. `_retry_wait()` accepts integer seconds or an HTTP-date from `Retry-After`; it is not an exponential-backoff policy. Other HTTP failures are not retried.

`FieldyClient.summaries()` projects fields from the first returned conversation page. It does not generate summaries locally, make a second summary request, or follow cursors. See [Summaries](features--summaries).

## Development boundary

`tests/test_client.py` injects `FakeOpener` and a fake sleep callback, so tests make no live requests. `scripts/check.py` checks Python syntax, imports, fixture JSON, tracked key literals, dependency metadata, and then invokes pytest. `.github/workflows/checks.yml` selects Python 3.12 and runs that same entry point.

## Size and boundaries

The tracked tree has five Python files totaling 860 physical lines: 242 in the client, 41 in the live smoke script, 254 in tests, and 323 in check/generator tooling. These counts include comments and blank lines. There is one build package, no database, no service process, and no frontend bundle.

| Source path | Responsibility |
| --- | --- |
| `fieldy_client.py` | Catalog, auth, transport, projection, CLI |
| `tests/test_client.py` | Stubbed behavior checks |
| `scripts/check.py` | Offline policy checks and pytest entry point |
| `tools/refresh_ops.py` | Maintainer-only catalog generation |
| `smoke.py` | Authenticated live verification |

See [By the numbers](by-the-numbers) for measurement details and [Patterns and conventions](how-to-contribute--patterns-and-conventions) for change constraints.
