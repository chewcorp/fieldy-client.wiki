# Patterns and conventions

`AGENTS.md` is the canonical rule file. This page explains the patterns used by the implementation; it does not override scope, acceptance criteria, or the harness adapters.

## Keep the client thin

`fieldy_client.py` keeps the catalog, transport, projection, and CLI in one module. Runtime imports must remain standard-library-only. `scripts/check.py` enforces the runtime import rule and rejects non-empty runtime dependency lists or optional extras in `pyproject.toml`.

The scope guard in `AGENTS.md` excludes async variants, pagination iterators, response models, caching, plugin interfaces, extra transport layers, and retry policies beyond one 429 retry. Discuss a scope-changing trade-off with the owner before implementing it.

## Dictionaries and shared seams

`FieldyClient.call()` in `fieldy_client.py` accepts a catalog name and keyword parameters, then returns parsed JSON without typed response models. `_auth_headers()` is the single authentication-header seam. `_fill_path()` consumes path parameters and URL-encodes their values before query/body construction.

The constructor accepts `api_key`, `base_url`, `urlopen`, and `sleep` overrides. Tests in `tests/test_client.py` use those seams rather than a second transport implementation. Do not turn these test seams into a plugin framework.

## Error and retry behavior

`FieldyError` in `fieldy_client.py` retains HTTP status and parsed body when available. Timeouts and URL failures also become `FieldyError`, but usually have no status. The CLI catches this exception, prints `error: ...` to stderr, and exits 1.

The retry path honors both supported `Retry-After` forms and preserves fractional remaining time for HTTP-dates. It retries a 429 once, not arbitrary failures. Missing or invalid delay headers yield zero wait.

## API facts and generated code

Before changing request or response shape, read `docs/open-questions.md`. The published spec owns API facts; CCP-629 owns scope and acceptance. Record divergences rather than silently inventing a resource or field.

`tools/refresh_ops.py` rewrites the marked `OPS` block in `fieldy_client.py`. Changes to the catalog should preserve its generation path. See [Operation discovery](features--operation-discovery).

## Cross-platform scripts and evidence

`AGENTS.md` requires scripts to remain runnable as `python <path>` across operating systems. Use `python scripts/check.py` as the check entry point and quote its printed interpreter version in handoffs.

Tests use recorded fixtures and stubbed HTTP, not live requests. Read and scrub fixtures before committing them. New behavior needs evidence that its tests can fail under a targeted contrary change, or an explicit statement that this was not established.

See [Development workflow](how-to-contribute--development-workflow), [Testing](how-to-contribute--testing), and [Design decisions](background).
