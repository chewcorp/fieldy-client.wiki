# Dependencies

The runtime has zero third-party dependencies. `pyproject.toml` declares Python >=3.12 and an empty dependency list; `AGENTS.md` requires keeping the library standard-library-only.

## Runtime and standard library

| Module | Role in `fieldy_client.py` |
| --- | --- |
| `urllib.request` | Requests and synchronous HTTP transport |
| `urllib.parse` | Path quoting and query encoding |
| `urllib.error` | HTTP and URL failure handling |
| `json` | Request serialization and response parsing |
| `os`, `sys` | Credential environment and CLI execution |
| `re` | Path placeholders |
| `time`, `datetime`, `email.utils` | Retry delays and HTTP-date parsing |

`smoke.py` adds no third-party runtime dependency. There is no MCP service, database, frontend bundle, or background server required by this client.

## Development and packaging

Pytest is the sole permitted development dependency under `AGENTS.md`, but it is not declared in project metadata. `.github/workflows/checks.yml` installs it with `python -m pip install pytest` without a version pin, then runs `python scripts/check.py`. CI selects Python 3.12; contributors should match that minor version.

`pyproject.toml` configures setuptools with `py-modules = ["fieldy_client"]` and package version 0.1.0. It has no explicit build-system stanza or dependency lockfile. Package installation may involve pip/build tooling even though the installed module has no runtime packages to resolve; installation was not validated during wiki preparation.

`scripts/check.py` uses standard-library AST inspection for runtime imports and `tomllib` to reject declared dependencies or optional extras. Its allowlist follows the running interpreter. It does not mechanically enforce the pytest-only development rule.

## External services

Authenticated calls depend on the hosted Fieldy public v2 API. `tools/refresh_ops.py` separately depends on the public documentation page and its embedded Scalar/OpenAPI format; it uses standard-library HTML, JSON, regex, and urllib handling. Refreshing writes the catalog, but normal operation discovery reads the local static catalog without network access.

Offline tests replace the opener, so they do not need the service or an issued key. See [Tooling](how-to-contribute--tooling), [Configuration](reference--configuration), and [Security](security).
