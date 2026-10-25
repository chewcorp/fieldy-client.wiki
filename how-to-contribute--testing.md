# Testing

Tests in `tests/test_client.py` use pytest, recorded JSON responses, and a stubbed HTTP opener. They make no live API calls and need no issued credential.

## Commands

From the repository root with Python 3.12 selected:

```bash
python -m pip install pytest
python -m pytest --collect-only tests/test_client.py
python scripts/check.py
```

These are contributor instructions, not commands executed for this page. The check script performs five static checks, then dispatches `python -m pytest -q` using its own interpreter. `pyproject.toml` sets the test directory and root import path.

During the shared wiki survey, collection under Python 3.12.3 failed because pytest was missing. No full test run was established; the five non-test checks and offline catalog discovery passed. See [Getting started](overview--getting-started).

## Test seams

The 15 tests in `tests/test_client.py` use `FakeOpener`, which queues `(status, body, headers)` responses and records requests. It raises `HTTPError` for queued error statuses, matching urllib's error path. The helper injects a placeholder key and records sleeps in a list instead of waiting.

Tests assert bearer headers, query encoding, path filling, JSON bodies, error conversion, one 429 retry, retry-date timing, summary projection, and CLI behavior. `monkeypatch` isolates environment changes and substitutes the module opener; `capsys` captures stdout and stderr.

## Fixtures and evidence

`tests/fixtures/conversations_list.json` supplies a conversation-list shape, including unlocked and locked summary cases; `tests/fixtures/unauthorized.json` supplies an authorization-error shape. Do not copy personal response content into logs. `AGENTS.md` requires reading and scrubbing any fixture before committing it, and demonstrating that a new or changed test fails under a targeted contrary change, or explicitly recording that this remains unproven.

## Live checks

`smoke.py` separately requests the current user and up to six summaries for the last seven days. It requires a real key and prints personal data. It never runs in CI. Live acceptance criteria 1 and 3 remain unproven in `docs/acceptance.md`; offline success cannot close them. See [Security](security) and [Debugging](how-to-contribute--debugging).
