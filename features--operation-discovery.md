# Operation discovery
Active contributors: Russell (project guidance; client implementation commits are agent-attributed).

## Purpose

Discovery lets callers inspect supported operations before making a [request](features--requests). It reads the static `OPS` dictionary bundled in `fieldy_client.py`; it does not retrieve a live schema.

## Catalog and output shapes

Each `OPS` entry maps an operation name to `(method, path, comma-separated parameters, description)`. The current catalog contains 26 operations:

| Resource prefix | Operations |
| --- | ---: |
| `conversations` | 5 |
| `memoryTemplates` | 5 |
| `sharables` | 5 |
| `speakerProfiles` | 5 |
| `tasks` | 4 |
| `transcriptions` | 1 |
| `user` | 1 |

Module-level `ops()` returns a list of dictionaries with `name`, `method`, `path`, `params`, and `doc`. `params` is a list of names, including an empty list for operations without parameters. `FieldyClient.ops()` delegates to it.

`python -m fieldy_client ops` prints aligned operation names, methods, paths, and comma-separated parameter names, **not descriptions**. This command and module-level `ops()` require no API key and perform no network access. The instance method is also local, but constructing its client still requires a key.

The catalog is descriptive rather than a validation schema: it does not encode parameter types or requiredness, and `call()` does not enforce the parameter-name list.

## Refresh and failure boundaries

The maintainer generator, `tools/refresh_ops.py`, fetches `https://api.fieldy.ai/docs`, extracts the embedded `scalarConfig`, HTML-unescapes and parses its JSON, then parses the configuration's `content` as the OpenAPI document. It collects operation parameter names and direct JSON-body properties, synthesizes short descriptions, sorts operation names, and replaces only the marked `OPS` block.

Fetch failures are reported with a nonzero return; missing configuration or replacement markers stop execution. Malformed JSON or an unexpected spec shape can raise parsing/key errors. There is no schema-compatibility or completeness check guaranteeing a nonempty catalog. Review generated changes rather than treating a successful write as proof of correctness. Runtime discovery remains offline even though refreshing is a networked, source-writing operation.

See [Tooling](how-to-contribute--tooling) for the maintenance workflow.

## Key source files

| Repository file | Responsibility |
| --- | --- |
| `/home/rgh/git/gh/chewcorp/fieldy-client/fieldy_client.py` | `OPS`, Python discovery, and CLI rendering. |
| `/home/rgh/git/gh/chewcorp/fieldy-client/tools/refresh_ops.py` | Spec extraction, catalog generation, and marker replacement. |
| `/home/rgh/git/gh/chewcorp/fieldy-client/docs/open-questions.md` | Published-spec evidence and API vocabulary. |
