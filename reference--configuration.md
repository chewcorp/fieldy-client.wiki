# Configuration

`fieldy_client.py` exposes constructor overrides and one credential environment variable. It has no configuration file loader or automatic `.env` support.

## Constructor

| Argument | Default | Behavior |
| --- | --- | --- |
| `api_key` | `None` | Reads `FIELDY_API_KEY` only for `None`; an explicit value wins. Falsy values raise `FieldyError`. |
| `base_url` | `https://api.fieldy.ai/api/public/v2` | Removes trailing slashes before appending operation paths. No destination allowlist is applied. |
| `urlopen` | `None` | Uses the module's opener alias, normally `urllib.request.urlopen`; tests inject a callable. |
| `sleep` | `None` | Uses `time.sleep`; tests inject a recorder for retry delays. |

`TIMEOUT = 30` in `fieldy_client.py` is passed to the opener in seconds. It is not a constructor argument or CLI setting. The CLI does not expose a base-URL or opener option; operation flags are parameters for the selected API call.

## CLI parameters

`_flags()` accepts `--name=value` and `--name value`. Values remain strings, duplicate names overwrite earlier values, and bare positional tokens raise an error. There is no automatic number, boolean, array, or nested-JSON conversion. Use Python arguments when a request needs structured JSON.

The `summaries` command requires `--startTime` and `--endTime`; additional flags pass through to the conversation listing. Generic `call OP` checks catalog membership and path placeholders but does not enforce required query parameters or schemas.

`ops` and top-level help need no key or network. Constructing `FieldyClient`, including for its instance `ops()` method, still requires a nonempty key. See [Requests](features--requests).

## Other settings

`smoke.py` fixes its live window to the last seven days and requests `pageSize=6`; these are not CLI configuration options. `tools/refresh_ops.py` separately fixes `DOCS_URL` to `https://api.fieldy.ai/docs` and uses its own 30-second fetch timeout. Runtime `base_url` overrides do not change that generator.

`pyproject.toml` requires Python >=3.12; development uses 3.12 to match CI. For credential handling and trusted destinations, see [Security](security). For setup, see [Getting started](overview--getting-started).
