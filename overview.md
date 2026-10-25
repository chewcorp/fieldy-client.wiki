# fieldy-client

fieldy-client is a small Python library and CLI for the Fieldy public API v2. It lets agents discover operations and retrieve conversation summaries without an MCP server or third-party runtime dependencies.

## Start here

- [Getting started](overview--getting-started): run the offline catalog, configure authentication, and install pytest.
- [Architecture](overview--architecture): follow a call from the CLI or Python client to Fieldy.
- [Features](features): operation discovery, generic requests, and summary projection.
- [Contribution guide](how-to-contribute): scope, checks, review, and acceptance.
- [Configuration](reference--configuration): environment variables, constructor seams, and timeouts.

## What ships

The product is one module, `fieldy_client.py`. It contains `FieldyClient`, `FieldyError`, a static 26-operation `OPS` catalog, and the CLI entry point. `pyproject.toml` declares version 0.1.0, Python 3.12 or newer, and no runtime dependencies.

`tools/refresh_ops.py` rebuilds the catalog from the published API reference. `tests/test_client.py` checks behavior with an injected HTTP opener; `smoke.py` is a separate, hand-run live check.

## Scope and evidence

`AGENTS.md` deliberately excludes async clients, pagination iterators, response models, caching, plugins, and a transport/model/package split. This wiki describes the current implementation rather than proposing those extensions.

`docs/acceptance.md` distinguishes offline evidence from live acceptance. At this revision, the ledger marks successful authenticated API behavior as unproven. A working catalog and green fixture tests do not prove a live summary call succeeds.

Documentation snapshot: commit `74d72dad16905a910ecf3900929d3b564f8f99fd` on `main`. See [Codebase history](lore) and [By the numbers](by-the-numbers).
