# Getting started

Use Python 3.12 for development to match CI. The runtime requires only the standard library; pytest is needed for checks, not for operation discovery or API calls.

## Run without credentials

From the repository root, with Python 3.12 selected as `python`:

```bash
python --version
python -m fieldy_client ops
python -m fieldy_client --help
```

The `ops` command in `fieldy_client.py` lists 26 operation names, HTTP methods, paths, and parameters. It does not instantiate an authenticated client or access the network. This is the smallest interactive verification path.

## Development setup

Create an isolated environment if needed:

```bash
python -m venv .venv
```

Activate it using your shell's normal mechanism: `source .venv/bin/activate` on POSIX shells or `.venv\Scripts\Activate.ps1` in PowerShell. Then install the sole development test dependency and run the documented checks:

```bash
python -m pip install pytest
python scripts/check.py
```

`AGENTS.md` requires the same Python minor version as CI because the import allowlist depends on the running interpreter. `.github/workflows/checks.yml` installs pytest without a version pin.

To collect the existing test file without executing tests:

```bash
python -m pytest --collect-only tests/test_client.py
```

During wiki preparation, Python 3.12.3 was available but pytest was not installed. Collection failed with `No module named pytest`; the full suite was not run. The offline catalog and the five non-test policy checks passed.

## Package installation

Running from the clone needs no package build. For installation into an environment, `pyproject.toml` defines the setuptools single-module package:

```bash
python -m pip install .
```

This installation command follows the checked-in packaging metadata; it was not executed during wiki generation. Packaging tools may need network access even though the installed client has no runtime dependencies.

## Authenticated calls

`README.md` explains how to create a key in Fieldy Settings, Developer Settings. Set it in the calling process:

```bash
export FIELDY_API_KEY="YOUR_FIELDY_API_KEY"
```

In PowerShell, use `$env:FIELDY_API_KEY = "YOUR_FIELDY_API_KEY"`. `fieldy_client.py` reads the environment directly and does not load `.env` files.

Use a read-only operation first:

```bash
python -m fieldy_client call user.get
python -m fieldy_client summaries --startTime 2026-09-01T00:00:00Z --endTime 2026-09-12T23:59:59Z
```

Choose a time window appropriate for your account. Output can contain personal data. Do not paste it into public logs or documentation.

`python smoke.py` performs a live user lookup and a summary request for the last seven days. It needs a real key and prints the results. It never runs in CI. See [Security](security), [Testing](how-to-contribute--testing), and [Debugging](how-to-contribute--debugging).
