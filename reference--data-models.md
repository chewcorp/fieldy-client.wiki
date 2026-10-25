# Data models

`fieldy_client.py` uses ordinary dictionaries and parsed JSON rather than response classes. The catalog describes operations, but it does not validate API schemas or coerce parameters.

## Catalog shapes

`OPS` maps an operation name to a four-field tuple:

| Position | Value |
| --- | --- |
| 0 | HTTP method string |
| 1 | Path template, possibly containing `{id}` |
| 2 | Comma-separated parameter names, or an empty string |
| 3 | Short operation description |

`ops()` returns a list of dictionaries containing `name`, `method`, `path`, `params`, and `doc`. Here `params` is a list of names, not the stored comma-separated string. CLI discovery prints all fields except `doc`. `tools/refresh_ops.py` builds catalog entries from operation IDs, parameter names, and direct JSON request-body properties, with synthesized descriptions.

## Responses and summaries

`_parse_body()` in `fieldy_client.py` returns parsed JSON, text when JSON decoding fails, or `{}` for an empty body. UTF-8 decoding replaces invalid bytes. There is no typed envelope guarantee for generic calls.

`summaries()` expects a mapping whose `items` contains conversation dictionaries. It projects only these fields:

| Output | Source |
| --- | --- |
| `id` | `item.get("id")` |
| `title` | `item.get("title")` |
| `summary` | `item.get("summary")` |
| `started_at` | `item.get("startTime")` |
| `locked` | `item.get("locked")` |

Missing item fields become `None`. Missing, null, or empty `items` yields `[]`; malformed non-mapping responses are not normalized into this shape. Only the returned page is projected. A null summary with `locked=True` can mean redaction, not absence; see [Summaries](features--summaries).

## Errors and test transport

`FieldyError` stores an exception message plus optional `status` and `body`. HTTP failures retain parsed body and status; normalized timeouts and URL failures generally have neither.

An injected opener receives a urllib `Request` and `timeout=30`, returning a context manager with `read()` bytes or raising transport errors. `FakeOpener` in `tests/test_client.py` queues `(status, body, headers)`, JSON-encodes non-byte bodies, and raises `HTTPError` for statuses >=400. This is a test contract, not a new runtime model layer.

See [Requests](features--requests), [Glossary](overview--glossary), and [Security](security) before recording response data.
