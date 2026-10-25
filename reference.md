# Reference

These pages collect the client's configuration surfaces, dictionary shapes, and dependency boundaries. They describe the checked-in implementation rather than replace the published Fieldy OpenAPI specification.

## Reference pages

| Page | Contents |
| --- | --- |
| [Configuration](reference--configuration) | Constructor arguments, credential lookup, fixed timeout, CLI flags, documentation URL |
| [Data models](reference--data-models) | Catalog tuples, discovery rows, raw responses, summary projection, errors, opener contract |
| [Dependencies](reference--dependencies) | Python support, standard-library roles, pytest, packaging, external services |

The client has no local database schema or typed response-model layer. `fieldy_client.py` accepts keyword parameters and returns parsed server data; discovery metadata is descriptive rather than a validation schema.

## Source map

| File | Reference role |
| --- | --- |
| `fieldy_client.py` | Runtime defaults, catalog, request encoding, response parsing |
| `pyproject.toml` | Python requirement, package version, module and pytest configuration |
| `tests/test_client.py` | Stub opener and assertions about request/response handling |
| `tools/refresh_ops.py` | Catalog generation and documentation extraction |
| `docs/open-questions.md` | Published-spec evidence for API facts |

For task-oriented explanations, use [Features](features): operation discovery explains the catalog, requests explains transport behavior, and summaries explains the one-page projection. [Getting started](overview--getting-started) supplies setup commands. Before using a custom destination or sharing response data, read [Security](security).
