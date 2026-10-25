# Tooling

`scripts/check.py` is the single offline check entry point. `.github/workflows/checks.yml` invokes it after setting up Python 3.12 and installing pytest.

## Checks

Run `python scripts/check.py` from the repository root with Python 3.12. Its checks are:

| Check | What it inspects |
| --- | --- |
| Python parses | AST parsing of tracked Python files; not type checking |
| Runtime imports are stdlib only | Imports in `fieldy_client.py` and `smoke.py`, allowing the first-party client |
| Fixtures are valid JSON | JSON files under fixture paths |
| No API key in a tracked file | Issued-key-prefix and literal-assignment heuristics |
| Declared dependencies are empty | Runtime dependencies and optional extras in `pyproject.toml` |

The dependency check fails if metadata is missing or cannot be parsed. The script then runs pytest with `-q` when `tests/test_*.py` exists; otherwise it reports the scaffold's no-tests case. This repository has tests, so missing pytest is a failure.

File discovery normally uses `git ls-files -z`, excluding untracked scratch files. If Git invocation fails, it falls back to a recursive file walk. These checks are narrower than a general linter or security audit.

## CI and packaging

`.github/workflows/checks.yml` runs on pushes to `main` and pull requests using Ubuntu. Its pytest installation is unpinned. `AGENTS.md` requires matching Python's minor version locally because the import allowlist comes from the running interpreter. Scripts must remain cross-platform `python <path>` commands.

`pyproject.toml` declares version 0.1.0, Python >=3.12, and a setuptools single-module layout. There is no explicit build-system stanza, formatter, type checker, coverage configuration, or hook configuration. See [Dependencies](reference--dependencies).

## Catalog refresh

`tools/refresh_ops.py` fetches the public documentation without auth, HTML-unescapes embedded `scalarConfig`, parses its OpenAPI content, and derives operations from operation IDs, parameters, and request-body properties. It synthesizes descriptions and rewrites the marked `OPS` block in `fieldy_client.py`. This is a source-changing maintainer action, not runtime discovery or a CI step. Review the resulting diff and extraction assumptions.

See [Operation discovery](features--operation-discovery) and [Testing](how-to-contribute--testing) for the catalog and test workflows.
