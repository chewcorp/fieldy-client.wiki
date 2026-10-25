# Glossary

These terms connect the Fieldy API vocabulary to the implementation. For the underlying API evidence, read `docs/open-questions.md`.

| Term | Meaning and source |
| --- | --- |
| Public v2 | Fieldy's hosted API at `https://api.fieldy.ai/api/public/v2`, the default base in `fieldy_client.py`. |
| Operation / op | A catalog key such as `conversations.list`; `OPS` maps it to an HTTP method, path, parameter names, and description in `fieldy_client.py`. |
| OPS | Static generated operation dictionary in `fieldy_client.py`; refreshed by `tools/refresh_ops.py`. |
| Conversation | The API record carrying title, content, summary, timing, and lock information. Public v2 does not call these records memories. |
| Summary | A server-provided conversation field. `FieldyClient.summaries()` projects it, rather than generating text. |
| Locked | API redaction indicator. A locked item with a null summary is redacted, not proof that no summary exists. |
| Window | Required `startTime` and `endTime` query parameters for conversation listing. The caller supplies them. |
| Cursor | API pagination token accepted by applicable catalog operations. The client does not automatically iterate pages. |
| FieldyError | Exception in `fieldy_client.py` with optional HTTP status and parsed body. |
| Opener | Injectable request callable used by `FieldyClient`; `FakeOpener` in `tests/test_client.py` replaces live HTTP. |
| Retry-After | Response header interpreted as delay-seconds or an HTTP-date for the client's single 429 retry. |
| CCP-629 | Work item owning scope and acceptance criteria, referenced by `AGENTS.md` and `docs/acceptance.md`. |
| Acceptance ledger | `docs/acceptance.md`, where claims are marked pass, fail, or unproven with evidence. |
| MCP | Model Context Protocol; the client intentionally does not require an MCP server. |

Continue with [Architecture](overview--architecture), [Operation discovery](features--operation-discovery), or [Data models](reference--data-models).
