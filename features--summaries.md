# Summaries
Active contributors: Russell (project guidance; client implementation commits are agent-attributed).

## Purpose

`FieldyClient.summaries(startTime, endTime, **kwargs)` exposes summary-related fields already supplied by Fieldy. It performs no text generation, transcript summarization, or second request for each conversation.

## Projection flow

The method calls `list_conversations(startTime, endTime, **kwargs)`, which delegates to `call("conversations.list", ...)` and therefore `GET /conversations`. It reads `.get("items") or []` from the returned object, then projects each item:

| Output field | Source field | Behavior |
| --- | --- | --- |
| `id` | `id` | Copied with `.get()`. |
| `title` | `title` | Copied with `.get()`. |
| `summary` | `summary` | Server-provided text or null; not synthesized. |
| `started_at` | `startTime` | Renamed without timestamp conversion. |
| `locked` | `locked` | Preserved, not converted to a boolean locally. |

Missing item fields become Python `None` and CLI JSON `null`. Missing or falsey `items` yields an empty list. There is no response-schema validation: a non-object response or malformed item can fail rather than being coerced.

A null summary with `locked: true` means content was redacted by Fieldy's history window, not simply absent. The projection retains both values so callers can preserve that distinction; it does not unlock or recover content. A missing `locked` field remains null rather than being silently treated as false. See [Data models](reference--data-models).

## Calling and boundaries

Both `startTime` and `endTime` are required arguments. The CLI explicitly checks for `--startTime` and `--endTime`:

```bash
python -m fieldy_client summaries --startTime 2026-09-01T00:00:00Z --endTime 2026-09-12T23:59:59Z
```

CLI flags remain strings; there is no local timestamp or range validation. Additional keyword arguments pass through to the [request layer](features--requests), including cataloged controls such as `cursor`, `pageSize`, and `mode`. Only the returned page is projected. The method does not follow cursors and discards pagination metadata, so its result is not a guarantee of every conversation in the window.

Modify `summaries()` for projection changes and keep the Python and CLI expectations in the stubbed tests aligned. Those tests demonstrate projection and locked/null preservation offline. `docs/acceptance.md` still marks successful live summary behavior **unproven**; fixture evidence is not authenticated service acceptance.

## Key source files

| Repository file | Responsibility |
| --- | --- |
| `/home/rgh/git/gh/chewcorp/fieldy-client/fieldy_client.py` | Listing delegation, projection, and CLI window checks. |
| `/home/rgh/git/gh/chewcorp/fieldy-client/tests/test_client.py` | Recorded-response projection and CLI assertions. |
| `/home/rgh/git/gh/chewcorp/fieldy-client/README.md` | Usage examples and redaction interpretation. |
| `/home/rgh/git/gh/chewcorp/fieldy-client/docs/acceptance.md` | Offline evidence and unproven live acceptance. |
