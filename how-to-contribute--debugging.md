# Debugging

Start with offline setup and catalog discovery before diagnosing live requests. `fieldy_client.py` has no logging platform: the CLI prints results to stdout and caught `FieldyError` messages to stderr with exit code 1.

## Common symptoms

| Symptom | Check or next step |
| --- | --- |
| `No module named pytest` | Install pytest into the Python 3.12 environment used for checks; see [Testing](how-to-contribute--testing). |
| `FIELDY_API_KEY is not set` | Set the process environment or pass `api_key=` in Python. An `.env` file alone is not loaded. |
| `unknown op` | Compare the exact name with `python -m fieldy_client ops`; names are catalog keys, not URL paths. |
| `missing path parameter` | Supply the placeholder, usually `id`, required by the catalog path. |
| Missing summary window | Supply both `--startTime` and `--endTime`; the convenience method requires them. |
| Unexpected body types | CLI flag values are strings. Use Python keyword arguments for typed or nested JSON values. |

Generic `call()` does not validate query requirements against the spec, so a missing conversation time window can instead fail remotely. Consult `docs/open-questions.md` rather than guessing at parameters.

## Transport and response failures

For HTTP failures, inspect `FieldyError.status` and a privately handled `body`. A 401 means the service rejected the request; verify credential configuration without printing the key. A 429 gets one retry honoring integer seconds or an HTTP-date in `Retry-After`; missing or invalid values mean zero delay. A second 429 is returned as an error, not retried indefinitely.

Timeouts and URL failures become `FieldyError` without a status. `fieldy_client.py` uses a 30-second opener timeout. Check local connectivity and proxy restrictions; `docs/open-questions.md` records that some agent sandboxes reject CONNECT even though normal hosts can reach Fieldy.

Non-JSON successful bodies return text, and empty bodies return `{}`. A later summary projection error can indicate an unexpected response shape; do not assume schema validation exists.

## Maintainer tools

`tools/refresh_ops.py` depends on embedded `scalarConfig` HTML and intact source markers. Extraction failures require checking that format, not guessing a plain spec URL. The tool rewrites runtime source. `smoke.py` exits 2 for a missing key and 1 for caught request errors.

See [Requests](features--requests), [Configuration](reference--configuration), and [Security](security) before sharing diagnostics.
