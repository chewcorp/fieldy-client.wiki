# Features
Active contributors: Russell (project guidance; client implementation commits are agent-attributed).

## Purpose

fieldy-client exposes three complementary capabilities: inspect available operations, invoke an operation, and project conversation summaries. All three live in the same `fieldy_client.py` module, not separate subsystems. Python callers use ordinary dictionaries and lists; the CLI provides discovery and JSON output without an MCP layer.

## Feature map

| Feature | Entry points | When to use it |
| --- | --- | --- |
| [Operation discovery](features--operation-discovery) | Module-level `ops()`, `FieldyClient.ops()`, CLI `ops` | Find operation names, methods, paths, and parameter names in the static 26-operation catalog. |
| [Requests](features--requests) | `FieldyClient.call()`, CLI `call OP` | Invoke cataloged reads or writes with caller-supplied parameters. |
| [Summaries](features--summaries) | `FieldyClient.summaries()`, CLI `summaries` | Select summary-related fields from one conversation-list response for an explicit time window. |

The catalog spans conversations, memory templates, sharables, speaker profiles, tasks, transcriptions, and the authenticated user. The generic request path supports these resources without creating a Python method for every operation. Convenience methods `list_conversations()` and `get_conversation()` delegate to that same path.

## Integration and modification points

Discovery is the offline starting point: module-level `ops()` and CLI `ops` require neither credentials nor network access. Constructing `FieldyClient` requires a key, including when only its `ops()` method will be used. Actual calls share the request implementation described on the requests page.

Catalog changes belong in the maintainer refresh workflow, while request behavior and summary projection are implemented in `FieldyClient`. Summaries reuse server-provided text; they do not generate prose or traverse subsequent pages. The README demonstrates the intended auth → discover → call sequence.

## Key source files

| Repository file | Responsibility |
| --- | --- |
| `/home/rgh/git/gh/chewcorp/fieldy-client/fieldy_client.py` | Shared catalog, client, summary projection, and CLI. |
| `/home/rgh/git/gh/chewcorp/fieldy-client/README.md` | Public discovery, authentication, and call examples. |
